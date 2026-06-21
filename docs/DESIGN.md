# toy-gateway 設計書

## 1. 目的・スコープ

`toy-gateway` は、Linux サーバ (systemd 管理) 上で動作する Go 製の単一バイナリのリバースプロキシである。  
本設計書では **MVP** として以下 2 つの機能を提供する。

- **機能 1 (本実装)**: あるポートを TLS パススルーして、1 つの HTTPS ホストに転送する
- **機能 2 (スタブ)**: あるポートで TLS 終端して HTTP でリバプロする。設定の枠だけ用意し、**ロジックは未実装**

### 位置付け

`toy-gateway` は提案書 [mistship-reverse-proxy (案)](https://github.com/azuki774/aether-builder/blob/master/docs/mistship-reverse-proxy-proposal.md) とトポロジーを共有する **本実装** である。提案書と本書の差分は、提案書が「TLS 終端 + ACME + Prometheus + IP allowlist + ホットリロード」を Must で定義しているのに対し、本書では **TLS パススルーを MVP とし、 TLS 終端側はスタブに留める** こと。機能 1 を最短で完成させ、運用に乗せてから機能 2 を拡張する。

### 想定利用形態

- 実行環境: Linux (systemd)、単一バイナリ
- 公開範囲: Tailscale 経由のアクセスを主とするが、本設計書では公開ネットワークの可否を規定しない (デプロイ環境で決定)
- 用途: mistship (k8s) クラスタ前段のリバプロ機能 1 (6443 パススルー) と、機能 2 の将来拡張

## 2. アーキテクチャ

### 全体構成図

```mermaid
flowchart LR
    Client[Client<br/>kubectl / ブラウザ]
    subgraph Proxy["toy-gateway (Linux VM / systemd)"]
        Main[main: 設定読込 + signal 処理]
        LS1["listener :6443<br/>TLS パススルー"]
        LS2["listener :443<br/>TLS 終端 (スタブ)"]
        Main --> LS1
        Main --> LS2
    end
    CP[mistship-con-cp:443<br/>k8s API]
    Backend[backend pool<br/>Tailscale 経由 HTTP<br/>将来拡張]
    Client -- HTTPS:6443 --> LS1 -- TLS パススルー --> CP
    Client -- HTTPS:443 --> LS2 -. 未実装 .-> Backend
```

### コンポーネント (MVP)

| 名前 | 役割 |
|---|---|
| `main` | 設定読込、listener 起動、SIGTERM/SIGINT ハンドラ |
| `config` | YAML 読込 (`gopkg.in/yaml.v3`)、デフォルト値適用 |
| `passthrough` | 機能 1: TLS パススルー (io.Copy 双方向) |
| `terminate` | 機能 2 スタブ: port を bind、接続受信時は warn ログを出して即 Close |
| `logger` | `log/slog` JSON 出力 |

### データフロー (機能 1: TLS パススルー)

```
[client] ──TLS─→ [toy-gateway :6443] ──TLS (生バイト)─→ [upstream:443]
              io.Copy 両方向           io.Copy 両方向
              (TLS ハンドシェイクには Proxy は介在しない)
```

- proxy は upstream の証明書チェーンを一切保持しない
- proxy はクライアントの TLS 終端を行わず、バイト列をそのまま双方向にコピーする
- ハンドシェイク失敗 / 接続失敗は双方の `io.Copy` の `error` として検出する

## 3. 設定スキーマ (YAML)

`/etc/toy-gateway/config.yaml` (パスは `toy-gateway -config <path>` で上書き可) に以下の構造で記述する。

```yaml
listen:
  passthrough:
    addr: ":6443"            # 機能 1 で bind するアドレス
    upstream: "mistship-con-cp:443"   # 機能 1 の転送先 (host:port)
    allowed_snis:                 # NEW: 許可する SNI のリスト (TLS ClientHello を peek してチェック)
      - "mistship-cp.azuki.blue"  #   空リスト = 全許可 (デフォルト)
    rate_limit:                   # NEW: per-IP TCP 接続レート (トークンバケット)
      per_ip_rps: 10              #   0 = レート制御なし (デフォルト)
      burst: 20                   #   トークンバケットの burst (per_ip_rps 未指定なら 0)
  terminate:
    addr: ":443"             # 機能 2 で bind するアドレス (MVP はスタブ)
log:
  level: "info"              # debug / info / warn / error
  format: "json"             # MVP は "json" 固定 ("text" は将来拡張)
shutdown:
  timeout: "30s"             # graceful shutdown の drain timeout (Go の time.Duration 形式)
```

### デフォルト値

| キー | デフォルト | 備考 |
|---|---|---|
| `listen.passthrough.addr` | `:6443` | 提案書の k8s API 用 |
| `listen.passthrough.upstream` | 必須 | 未設定なら起動失敗 |
| `listen.passthrough.allowed_snis` | `[]` (空) | 空 = 全許可 |
| `listen.passthrough.rate_limit.per_ip_rps` | `0` (無制限) | 0 = レート制御なし |
| `listen.passthrough.rate_limit.burst` | `per_ip_rps` の値 | per_ip_rps=0 なら 0 |
| `listen.terminate.addr` | `:443` | 提案書のアプリ群用 |
| `log.level` | `info` | `slog.Level` に変換 |
| `log.format` | `json` | MVP は json のみ |
| `shutdown.timeout` | `30s` | drain 待ち時間 |

### バリデーション

| 条件 | 挙動 |
|---|---|
| `listen.passthrough.addr` が空 | 機能 1 を起動しない (info ログ) |
| `listen.passthrough.addr` あり + `upstream` 空 | 設定エラー → `exit 1` |
| `listen.passthrough.addr` あり + `upstream` あり | 機能 1 を起動 |
| `listen.terminate.addr` が空 | 機能 2 を起動しない (info ログ) |
| `listen.terminate.addr` あり | 機能 2 スタブを起動 |
| `listen.passthrough.addr` と `listen.terminate.addr` が同一文字列 | 設定エラー → `exit 1` (1 プロセスで 1 port は 1 listener) |
| 未知のキー | 警告ログを出して無視 (将来拡張のため) |
| 機能 1 / 機能 2 ともに起動対象がない | 設定エラー → `exit 1` (何もしないバイナリは不正) |
| `rate_limit.burst` のみ設定で `per_ip_rps` 未設定 (0) | 設定エラー → `exit 1` (burst だけあっても無意味) |
| 起動時の bind 失敗 (片方の機能だけ) | warn ログを出して該当 listener をスキップ、他機能の起動は継続 |
| 起動時の bind 失敗 (両機能とも) | 設定エラー → `exit 1` |

## 4. 機能 1: TLS パススルー

### 仕様

- `listen.passthrough.addr` で TCP listener を起動
- 接続を 1 件受信したら、以下の順序で処理する:
  1. **SNI peek**: クライアントからの TLS レコードヘッダ + ClientHello メッセージの SNI 拡張を読み取る (TLS 1.2/1.3 共通、平文)
  2. **SNI allowlist チェック**: `listen.passthrough.allowed_snis` が空でなければ、SNI が含まれているか確認
  3. **per-IP レート制限**: クライアント IP ごとに `golang.org/x/time/rate` のトークンバケットで TCP 接続レートを制御
  4. **upstream 接続**: `net.Dial("tcp", upstream)` で upstream に接続
  5. **io.Copy 双方向**: goroutine 2 本で `io.Copy` を実行
- SNI allowlist / レート制限で reject された場合、**upstream にバイトを 1 byte も流さない** (Tee しない)
- どちらかの `io.Copy` が `nil` 以外の `error` を返したら、両方の conn を `Close` する
- 接続確立と切断のタイミングで **構造化ログ** を出力する (ログ仕様は §6)

### SNI 比較仕様

- 比較は **case-insensitive exact match** (RFC 6066 §3 準拠)
- ワイルドカード (`*`)、suffix match (`*.azuki.blue`)、正規表現は**未対応** (将来拡張)
- ポート番号付きの SNI には対応しない (TLS 拡張の server_name は host のみ)
- SNI が空 (SNI 拡張そのものがない、または host_name が空) の場合は **reject** 扱いとする

### 「防弾」性質の維持

機能 1 では以下を維持し、proxy プロセスが侵害されても cert / 鍵 / HTTP 中身が漏洩しない:

- proxy は upstream の cert / 鍵を**一切保持しない** (TLS 終端しない)
- ログに HTTP ヘッダ / body を出力しない
- SNI は平文の TLS 拡張で機密情報ではないため peek 対象として許容
- SNI allowlist / レート制限は upstream に到達**前**に reject するため、upstream 側に攻撃が到達しない

### 受け入れ基準

- 自己署名証明書を立てるテスト用 upstream へ、proxy を介して TLS ハンドシェイクが成功する
- `allowed_snis` に含まれていない SNI の ClientHello を受信したら、upstream に接続せず即 Close する
- `rate_limit.per_ip_rps` を超える接続レートで同一 IP から接続したら、超過分を即 Close する
- upstream が未起動なら、proxy 側で dial エラーを warn ログに出して接続を終了する
- 接続を多数同時確立しても、リークせず全て終了する (テストで検証)

### エラーハンドリング

| 状況 | 挙動 |
|---|---|
| listener の bind 失敗 | §3 バリデーション参照 (片方失敗 → スキップ + warn ログ、両方失敗 → `exit 1`) |
| SNI peek 失敗 (TLS ClientHello でない / SNI 拡張なし) | warn ログ + 接続 Close、upstream に到達しない |
| SNI が allowlist 外 | warn ログ + 接続 Close、upstream に到達しない |
| IP トークンバケット枯渇 | warn ログ + 接続 Close、upstream に到達しない |
| `upstream` への dial 失敗 | warn ログを出して接続を Close |
| `io.Copy` の `io.EOF` | info ログ (正常終了) |
| `io.Copy` のその他 `error` | warn ログ (異常終了) |
| context キャンセル (shutdown) | 全 conn を Close、drain timeout 後に強制 Close |

## 5. 機能 2: TLS 終端 + HTTP リバプロ (スタブ)

### 仕様 (MVP)

- `listen.terminate.addr` が設定されていれば port を bind して listener を起動
- 接続を 1 件受信したら、`warn` ログ (構造化) を 1 行出して即 `Close`
- `upstream` / `backends` / cert 関連のキーは **読み込まない** (将来拡張用プレースホルダ)

### 受け入れ基準

- 設定に `terminate` セクションがあれば `:443` で bind でき、listen ソケットが `LISTEN` 状態になる
- クライアントから接続すると、1 行 warn ログが出て即切断される (TLS ハンドシェイクも成立しない)
- 設定に `terminate` セクションがなければ、bind しない (エラーにしない)

### 将来拡張の方針

- ACME (Let's Encrypt) 内蔵 / cert ファイルパス指定の選択
- SNI ベースで upstream プールを切り替えるロジック
- プール内ラウンドロビン
- `crypto/tls` で TLS 終端

これらは本 MVP のスコープ外とし、§11 のオープンな論点として記録する。

## 6. ログ仕様

### ライブラリ

- 標準 `log/slog` を使用
- handler は `slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: <parsed>})` 固定
- `log.format` フィールドは将来のテキスト fallback 用に予約 (MVP は無視)

### 出力形式 (1 行 1 JSON event)

機能 1 の例:

```json
{"time":"2026-06-21T10:00:00Z","level":"INFO","msg":"passthrough accepted","client":"100.64.0.1:51234","upstream":"mistship-con-cp:443","listen":":6443"}
{"time":"2026-06-21T10:00:01Z","level":"INFO","msg":"passthrough closed","client":"100.64.0.1:51234","duration_ms":1234,"bytes_c2u":5678,"bytes_u2c":1234}
```

機能 2 スタブの例:

```json
{"time":"2026-06-21T10:00:02Z","level":"WARN","msg":"terminate listener: feature not implemented, closing connection","client":"100.64.0.2:51235","listen":":443"}
```

### 必須フィールド

| フィールド | 機能 1 接続開始 | 機能 1 接続終了 | 機能 2 スタブ |
|---|---|---|---|
| `time` | ✓ | ✓ | ✓ |
| `level` | INFO | INFO / WARN | WARN |
| `msg` | "passthrough accepted" | "passthrough closed" | "terminate listener: feature not implemented, closing connection" |
| `listen` | ✓ | ✓ | ✓ |
| `client` | ✓ | ✓ | ✓ |
| `upstream` | ✓ | - | - |
| `bytes_c2u` | - | ✓ (client → upstream) | - |
| `bytes_u2c` | - | ✓ (upstream → client) | - |
| `duration_ms` | - | ✓ | - |
| `err` | - | 異常終了時のみ | - |

## 7. Graceful Shutdown

### シグナル

- `SIGTERM` / `SIGINT` を受信したら shutdown を開始

### 手順

1. 全 listener を `Close` して新規接続を拒否
2. 既存接続 (in-flight) の goroutine が自然に終了するのを待つ
3. `shutdown.timeout` (デフォルト 30s) 経過後も残った conn は `SetDeadline(time.Now())` で強制 Close
4. `slog` のハンドラを `Close` してプログラム終了

### 受け入れ基準

- SIGTERM 受信時に新規接続が来ても即拒否される
- 進行中の接続は shutdown.timeout まで猶予がある
- shutdown.timeout 経過後の強制 Close で conn リークしない

## 8. テスト戦略

### フレームワーク

- 標準 `go test ./...`
- 外部依存なし

### テストケース (機能 1)

| テスト名 | 検証内容 |
|---|---|
| `TestPassthrough_HappyPath` | 自己署名証明書の upstream へ TLS ハンドシェイクが proxy 越しに成立 |
| `TestPassthrough_UpstreamDown` | upstream 未起動時に dial 失敗を warn ログ + 接続終了で処理 |
| `TestPassthrough_MultipleConcurrent` | 100+ の同時接続をリークなく処理 |
| `TestPassthrough_BidirectionalBytes` | client → upstream / upstream → client 両方向のバイトが正しく転送される |
| `TestPassthrough_ContextCancel` | shutdown context のキャンセルで接続を強制終了 |
| `TestPassthrough_SNIAllowed` | `allowed_snis` 内の SNI を含む ClientHello で通過 |
| `TestPassthrough_SNIDenied` | `allowed_snis` 外の SNI で reject、upstream は呼ばれない |
| `TestPassthrough_SNIEmptyList` | `allowed_snis` が空リストなら全 SNI 許可 (後方互換) |
| `TestPassthrough_SNIPeekFails` | TLS ClientHello でないバイト列 (例: 平文 HTTP) で reject |
| `TestPassthrough_RateLimit_Allowed` | `per_ip_rps` 以下の接続は通る |
| `TestPassthrough_RateLimit_Exceeded` | `per_ip_rps` 超過で reject、upstream は呼ばれない |
| `TestPassthrough_RateLimit_PerIP` | IP ごとに独立したトークンバケット (A 枯渇でも B は通る) |

### テストケース (機能 2 スタブ)

| テスト名 | 検証内容 |
|---|---|
| `TestTerminateStub_BindAndClose` | `:443` で bind でき、接続受信で即 Close + warn ログ出力 |
| `TestTerminateStub_NotConfigured` | 設定に `terminate` セクションがない場合、bind しない |

### テストケース (shutdown)

| テスト名 | 検証内容 |
|---|---|
| `TestShutdown_DrainInFlight` | SIGTERM 後に in-flight 接続を drain して終了 |
| `TestShutdown_TimeoutForcesClose` | drain timeout 経過後の強制 Close |

### テスト用証明書の生成

- `crypto/tls` パッケージの `tls.X509KeyPair` でテスト中に自己署名証明書を生成
- ヘルパ関数 `newTestTLSServer(t *testing.T) (net.Listener, func())` を `internal/testutil` に置く

## 9. ビルド / デプロイ

### Makefile ターゲット

| ターゲット | コマンド | 用途 |
|---|---|---|
| `build` | `CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o bin/toy-gateway ./cmd/toy-gateway` | 単一バイナリ生成 |
| `test` | `go test ./...` | テスト実行 |
| `vet` | `go vet ./...` | 静的解析 |
| `fmt` | `gofmt -s -w .` | フォーマット |
| `clean` | `rm -rf bin/` | ビルド成果物削除 |
| `install` | `install -m 0755 bin/toy-gateway /usr/local/bin/toy-gateway` | インストール |

### systemd unit (運用側で配置するリファレンス)

```ini
[Unit]
Description=toy-gateway reverse proxy
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=toy-gateway
Group=toy-gateway
ExecStart=/usr/local/bin/toy-gateway -config /etc/toy-gateway/config.yaml
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
AmbientCapabilities=NET_BIND_SERVICE
CapabilityBoundingSet=NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
```

- `User=toy-gateway` (UID 1000+) で実行
- `:443` / `:6443` の bind に必要な `NET_BIND_SERVICE` のみ capability を許可
- 設定ファイル / ログは volume mount ではなくホストファイル (`/etc/toy-gateway/`) を直接読む

## 10. 非機能要件

### セキュリティ

- 非 root (UID 1000+) で動作
- capability は `NET_BIND_SERVICE` のみ
- TLS パススルー側で証明書・秘密鍵を一切保持しない
- 設定ファイルに秘密情報を含めない (cert / private key はファイルパス指定のみ、MVP は cert を持たない)
- 構造化ログに秘匿情報を出力しない (Basic 認証ヘッダ等)

### 可用性

- 単一プロセス、単一 VM。HA は将来拡張
- 緊急時の代替経路は Tailscale 経由 SSH で確保 (運用側で担保)

### 保守性

- 単一バイナリ (CGO 無効、静的リンク) でデプロイが容易
- 設定ファイルは YAML で可読性重視
- ログは JSON 1 行 1 event で journald / Loki 集約が容易

### パフォーマンス

- 機能 1 は `io.Copy` のため CPU 負荷は TLS 終端を行わない分軽い
- 100+ 同時接続を想定 (Goroutine 1 接続 = 1 セットの 2 本で処理)

## 11. スコープ外 (本 MVP)

以下は提案書の Must / Should / Could だが、本 MVP のスコープ外とする:

- **L4 IP allowlist** — 運用環境で Tailscale 限定にすれば不要、別レイヤで担保
- **ACME クライアント内蔵** — 機能 2 拡張時に追加
- **cert ファイルパス指定 / SIGHUP ホットリロード** — 機能 2 拡張時に追加
- **Prometheus メトリクス (`:9090/metrics`)** — 将来拡張
- **upstream ヘルスチェック** — 将来拡張
- **GeoIP フィルタ** — 将来拡張
- **HTTP 単位のレートリミット (qps)** — TLS 終端が必要なため機能 2 拡張
- **リクエスト単位の詳細ログ (path / status / latency)** — 機能 2 拡張時に追加
- **OpenTelemetry tracing** — 将来拡張

## 12. オープンな論点

### 12.1 機能 1 の upstream 数

現状 `listen.passthrough.upstream` は **1 つの host:port のみ** を許容する設計。  
複数 upstream への対応 (ラウンドロビン、ヘルスチェック、フェイルオーバー) は将来拡張とする。

### 12.2 機能 2 の upstream 選択方式

提案書では「SNI ごとに upstream プール + プール内ラウンドロビン」だが、Toy としてどこまで簡略化するかは機能 2 実装時に再検討する。

### 12.3 公開範囲

本設計書では 443 / 6443 の公開範囲 (Tailscale 限定 / 公開ネットワーク / 両方) を規定しない。  
デプロイ時の運用設計 (firewall / Cloudflare Tunnel 等) で決定する。

### 12.4 配布のマルチプラットフォーム対応

現状 Linux のみ。macOS / FreeBSD 等への対応は Go のクロスコンパイル容易性を生かして必要時に追加。

### 12.5 設定のホットリロード

MVP では SIGHUP による設定リロードは未対応 (プロセス再起動で代用)。将来 SIGHUP 対応を入れるかは機能 2 拡張と併せて判断。

### 12.6 per-IP トークンバケットの GC 戦略

`rate_limit` を有効にした場合、IP ごとに `*rate.Limiter` を保持するとメモリが膨大になり得る。以下の GC 戦略を実装時に決定する (本 MVP のスコープ):

- アクセスがあった時刻を記録し、最終アクセスから N 分経過したエントリを定期的に削除 (例: 5 分)
- GC のための goroutine を 1 本起動し、tick は 1 分程度
- GC 実施中も proxy 本体にはブロックしない

具体的な閾値 (N 分 / tick 間隔) は実装計画の段階で決定する。

## 13. 関連ドキュメント

- 提案書: <https://github.com/azuki774/aether-builder/blob/master/docs/mistship-reverse-proxy-proposal.md>
- README: [`README.md`](./README.md)
