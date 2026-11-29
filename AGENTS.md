# AGENTS.md

同人サークル NP-complete の紹介サイト。頒布物の一覧をタグで絞り込める静的サイト。

## 基本方針

- 特定のバージョンや設定値は本文に固定しない。正確な情報は `package.json` や各設定ファイルを参照する。
- 依存ライブラリやツールは更新されていく前提で、古い書き方に固執しない。

## 構成

- `src/` — アプリ本体 (HTML のエントリ、コンポーネント、スタイル)
- `src/javascripts/books/` — 一覧表示まわり。`list.yml` が掲載データ
- `terraform/` — インフラ定義
- `.github/workflows/` — CI とデプロイ

## 開発

- 操作は npm scripts を入口にする (詳細は `package.json` を参照)。
- 変更後は lint を実行する。
- Node のバージョンは `.node-version` に従う。

## データ

- 掲載内容の更新は `src/javascripts/books/list.yml` で行う。
- 各エントリはタイトル、イベント、一意な `repo`、タグを持つ。
- `repo` は PDF とソースのリンクに使う。タグは複数選択で AND 絞り込み。

## コーディング

- フォーマットや lint の細則はツールの設定に委ねる (`biome.json`、`.stylelintrc.js`)。
- 既存コードの書き方に合わせ、余計なコメントは避ける。
- React コンポーネントは関数コンポーネント + フックのスタイル。
