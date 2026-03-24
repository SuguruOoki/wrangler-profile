# wrangler-profile

Cloudflare Wrangler のマルチアカウント切り替えツール。

Wrangler にはネイティブのプロファイル管理機能がないため、環境変数ベースで複数の Cloudflare アカウントを簡単に切り替えられるシェルラッパーです。

## インストール

```bash
# スクリプトをPATHの通った場所にコピー
curl -fsSL https://raw.githubusercontent.com/SuguruOoki/wrangler-profile/main/wrangler-profile -o ~/bin/wrangler-profile
chmod +x ~/bin/wrangler-profile

# シェル起動時の自動読み込み（推奨）
echo '[[ -f ~/.wrangler/profiles/.env.current ]] && source ~/.wrangler/profiles/.env.current' >> ~/.zshrc
```

## 使い方

### プロファイル追加

```bash
wrangler-profile add personal
wrangler-profile add work
```

対話式で API Token と Account ID を入力します。
API Token は [Cloudflare Dashboard](https://dash.cloudflare.com/profile/api-tokens) で作成してください。

### プロファイル切り替え

```bash
wrangler-profile use work
source ~/.wrangler/profiles/.env.current
```

### 一時的に別アカウントで実行

```bash
wrangler-profile exec personal -- wrangler deploy
wrangler-profile exec work -- wrangler pages deploy ./dist
```

### その他のコマンド

```bash
wrangler-profile list       # 全プロファイル一覧（●が現在のプロファイル）
wrangler-profile current    # 現在のプロファイル表示
wrangler-profile whoami     # wrangler whoami 実行
wrangler-profile remove old # プロファイル削除
wrangler-profile env work   # eval用の環境変数出力
```

### eval で即時反映

```bash
eval "$(wrangler-profile env work)"
```

## 仕組み

- `~/.wrangler/profiles/<name>.env` にプロファイルごとの設定を保存
- `CLOUDFLARE_API_TOKEN` と `CLOUDFLARE_ACCOUNT_ID` 環境変数で Wrangler の認証を制御
- プロファイルファイルは `chmod 600` で保護

### ディレクトリ構造

```
~/.wrangler/profiles/
├── .current          # 現在のプロファイル名
├── .env.current      # 現在のプロファイルの環境変数（source用）
├── personal.env      # プロファイル: personal
└── work.env          # プロファイル: work
```

## 要件

- Bash 4+
- [Wrangler](https://developers.cloudflare.com/workers/wrangler/) がインストール済み
- Cloudflare API Token（[作成手順](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)）

## ライセンス

MIT
