# tansu

ローカルで動く Notion 風のデータベース / CMS。自由にプロパティを定義した表を SQLite に持ち、Web 画面で閲覧・絞り込み・入力し、AI agent からは CLI と MCP サーバーで読み書きする。コアと CLI / MCP / サーバーは Rust (Cargo workspace の `crates/`)、Web 画面は TypeScript × React (`web/`)。最初のユースケースは複数リポジトリの QA.md の置き換え。ドキュメントとコードのコメントは日本語で書く (`documents/DIRECTION.md`「決めたこと」2026-10-08)。

## 文書

- `documents/DIRECTION.md`: なぜ作るか・何で判定するか・MVP に必要な機能の正。ここで決まっていない事項は agent が決めて「決めたこと」の表に記録する
- `documents/PROJECT.md`: 要件と制約の正 (構成・汎用の DB・CLI・QA 層・制約)。設計の決定を変える時は同じ変更の中で更新する
- `documents/data-model.md`: 論理的な型と SQLite への持ち方の正 (汎用層の型の定義は `crates/core/src/model.rs`、QA 層の 4 つの表の定義は `crates/core/src/qa/mod.rs`)
- `documents/cli-contract.md`: castle の skill とゲートが依存する CLI の契約 (引数・JSON の形・exit code)。契約を変える時は同じ変更の中で更新する
- `.claude/rules/sqlite-database.md`: SQLite のデータの持ち方。`.claude/rules/synthetic-fixtures.md`: 本物の QA.md をリポジトリに入れない

## 検証

ビルド・テスト・ブラウザをどのマシンで動かすかは、このリポジトリでは決めず、ユーザー設定 (`~/.claude/CLAUDE.md` と、verify skill `~/.claude/skills/verify/SKILL.md` の「実行場所の判定」、agent-browser skill `~/.claude/skills/agent-browser/SKILL.md` の「ローカル / リモート (webtunnel) の使い分け」) に従う。下は、このリポジトリに固有の入口だけを書く。

- ブランチを push して PR を作ると、PR ごとに CI (`.github/workflows/ci.yml`) が動く。PR の無いブランチで動かす時: `gh workflow run ci.yml --ref <ブランチ>`
- CI の手順が検証コマンドになる。`rust` job: `rustup toolchain install` (`rust-toolchain.toml` の版を入れる) → `cargo fmt --all --check` → `cargo clippy --workspace --all-targets --locked -- -D warnings` → `cargo test --workspace --locked` → `cargo build --release --locked -p tansu-cli` → `./target/release/tansu --version` (ビルドしたバイナリの起動確認)。`web` job: `bun install --frozen-lockfile --cwd web` → `bun run --cwd web lint` (Biome の lint と整形の検査) → `bun run --cwd web typecheck` → `bun run --cwd web test` → `bun run --cwd web build`。E2E (`.github/workflows/e2e.yml`) は PR ごとには動かさない (E2E を PR の必須チェックにしない方針は bannzai/castle の setup-ci skill)。GitHub Actions で動かす時は `gh workflow run e2e.yml --ref <ブランチ>` で起動する: `web/` のビルド → `cargo build --release --locked -p tansu-cli` (`web/dist` を埋め込む) → `bunx playwright install --with-deps chromium` → `bun run --cwd web test:e2e`
- 引数なしの `make` は、人が手で動作確認するための入口で、サーバーを起動して http://127.0.0.1:7979 (ポートの既定は `documents/PROJECT.md` の `serve` の行) をブラウザで開く (`Makefile` の `web`。`web/` と `tansu-cli` をビルドしてから `tansu serve --port $TANSU_PORT` を起動し、`$TANSU_HOME/token` のトークン付きの API が応答してから `#token=` 付きの URL でブラウザを開く。`TANSU_PORT` の既定は 7979)。`make cli` は `web/dist` を埋め込んだ CLI の単一バイナリを `~/.local/bin/tansu` に置く (tansu は `web/dist` をビルド時に埋め込む。`crates/server/build.rs`)。検査・テストは含めず CI が行う
- 結果を待って読む: `gh pr checks <PR> --watch`。失敗は `gh run view <run ID> --log-failed`
- 画面の確認: 画面の振る舞いを足す時は Playwright の E2E (`web/e2e/`。Biome と tsc の検査の対象) でその画面を操作してスクリーンショットを保存し、PNG を Read して判断する。そのスクリーンショットが変更の証拠になる。GitHub Actions で動かす時: dispatch で起動した `e2e.yml` の run が E2E を動かし、スクリーンショットを `e2e-screenshots` artifact として上げる。dispatch の run は PR の checks に出ず、artifact は E2E が失敗しても上がるため、成否は `gh workflow run e2e.yml --ref <ブランチ>` が出力する run の URL の末尾の run ID を `gh run watch <run ID> --exit-status` に渡して確かめる (dispatch は `e2e.yml` が default ブランチにある時だけ受け付けられる)。スクリーンショットは `gh run download <run ID> -n e2e-screenshots -D ./tmp/e2e-screenshots-<run ID>` で取得する
- CI には本物の QA.md も DB も無い。テストと E2E は `TANSU_HOME` を一時ディレクトリにし (DB と利用記録がその下に入る)、`fixtures/` の手書きの合成 QA.md を取り込んで確認する (`.claude/rules/synthetic-fixtures.md`)
- このリポジトリは public のため、commit・PR への添付・artifact にする画面は、`TANSU_HOME` を一時ディレクトリにして `fixtures/` の手書きの合成 QA.md を取り込んだものだけにする (テスト・E2E・手での画面の確認のどれも同じ)。既定の `TANSU_HOME` (`~/.tansu`) には本物の QA の記録が入るため、その画面のスクリーンショット・録画は commit も添付もしない (`.claude/rules/synthetic-fixtures.md`)
- webtunnel (GitHub Actions の runner 上の Chromium を操作する `webtunnel` skill) を使う時: caller workflow は `.github/workflows/browser-session.yml` (runner で `fixtures/` を取り込んだサーバーを起動する) で、Secrets (`TS_OIDC_CLIENT_ID` / `TS_OIDC_AUDIENCE`) の登録は「ユーザー作業の一覧」issue に載せている。public リポジトリでは録画とスクリーンショットの artifact が公開されるため、本物の QA.md を取り込んだ画面を表示しない
- 本物の QA.md (10 リポジトリ・158 ファイル) での取り込みの確認は CI では行わず、castle の import → 削除の skill (https://github.com/bannzai/castle/issues/1359 ) が bannzai のマシンで行う (本物の QA.md はこの public リポジトリと CI に置かないため。`.claude/rules/synthetic-fixtures.md`)

<!-- ai-review-config begin -->
<!--
このブロックは自動生成です。直接編集せず、テンプレートを更新してから再生成してください。
内容は AI コードレビュー時の挙動指示であり、コードベース自体への規約ではありません。
-->

## レビュー時の応答スタイル

- 応答は日本語で行う

## レビュー範囲外

以下は自動レビューで指摘しない (別の検出経路があるため):

- コンパイルエラー・型エラー (ローカル/CI のビルドで検出される)
- Lint/フォーマット違反 (リンター・フォーマッターで検出される)
<!-- ai-review-config end -->
