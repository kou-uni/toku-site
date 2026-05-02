# toku-site

Tsumu(積)— プレゼン用静的サイト。

## 中身

- `index.html` — ランディング(概要 / Sui object 一覧 / 設計の約束)
- `pitch.html` — フル版ピッチ(Marp 22枚)
- `pitch-2min.html` — 2分版ピッチ
- `pitch-story.html` — ストーリー版(あかりの30日)
- `slides/` — 上記の Markdown ソース
- `assets/` — デモ録画・スクリーンショット置き場(後追加)

## 開発

スライド側を編集したら、ルートで再レンダ:

```bash
npx -y @marp-team/marp-cli slides/tsumu-pitch.md      --html -o pitch.html      --allow-local-files
npx -y @marp-team/marp-cli slides/tsumu-pitch-2min.md --html -o pitch-2min.html --allow-local-files
npx -y @marp-team/marp-cli slides/tsumu-pitch-story.md --html -o pitch-story.html --allow-local-files
```

## デプロイ

Vercel に接続済み(GitHub 連携で `main` push 自動デプロイ)。

## 関連リポジトリ

- 実装: [kou-uni/toku-wo-tsumu](https://github.com/kou-uni/toku-wo-tsumu) — Sui Move パッケージ / chat-app / claim-app / OpenClaw skill
