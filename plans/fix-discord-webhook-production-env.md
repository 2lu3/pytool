# fix: Discord webhook が production environment secret を参照できない

日付: 2026-08-03

## 背景

`DISCORD_WEBHOOK` は GitHub Environments の `production` に Environment secret として設定されている。
一方 `increment_version.yml` の Notify discord は `${{ secrets.DISCORD_WEBHOOK }}` を参照しているが、ジョブに `environment` 指定がないため secret を読めない。

## 方針

`increment_version` ジョブに `environment: production` を追加し、Environment secret を参照できるようにする。

## 手順

1. `.github/workflows/increment_version.yml` の `increment_version` ジョブに `environment: production` を追加
2. main へのマージ後、workflow 実行で Discord 通知が届くことを確認
