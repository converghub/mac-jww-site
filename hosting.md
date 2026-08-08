# Hosting Notes — GitHub Pages
最終更新: 2026-08-09

## 初回リリース構成
- **公開 URL**: `https://converghub.github.io/mac-jww-site`
- **ホスティング**: GitHub Pages（public repository `converghub/mac-jww-site`）。
- **ビルド**: `docs/appstore/site/` をそのまま移植し、Jekyll で Markdown をレンダリング。
- **独自ドメイン**: 初回リリースでは使用しない。取得・DNS・証明書・メール運用が揃った将来版で別 gate とする。

## ディレクトリ構成案（mac-jww-site）
```
mac-jww-site/
├─ _config.yml
├─ index.md
├─ support.md
├─ privacy.md
└─ terms.md
```

## デプロイ手順（GitHub Pages）
1. `mac-jww-site` リポジトリを作成し、`docs/appstore/site/` 配下の Markdown と `_config.yml` をルートへコピー。
2. GitHub Pages を `main` ブランチ / `/` ディレクトリで有効化。
3. `https://converghub.github.io/mac-jww-site` と `/support`、`/privacy`、`/terms` を HTTPS で確認する。

## SSL/TLS
- `github.io` の HTTPS を利用する。独自ドメイン用 `CNAME` は追加しない。

## 定期確認
- 6 か月ごとに GitHub Issues の公開・投稿可否と案内文を確認。
- プライバシーポリシー改訂があった際は、App Store Connect の URL も同時に更新する。
