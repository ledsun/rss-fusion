# RSS Fusion

複数の RSS / Atom フィードを統合し、重複 URL とブラックリスト URL を除外した `merged.xml` と `news.xml` を生成して GitHub Pages で公開するリポジトリです。

- サーバ不要（静的ファイルのみ）
- GitHub Actions で2時間毎に更新
- GitHub Pages 公式アクション（artifact → deploy）で公開

## できること

- 複数フィードを取得して統合
- URL 完全一致で重複排除
- `blacklist.txt` の prefix 一致で除外
- GitHub リリースのプレリリース（alpha/pre/nightly 等）を除外
- gihyo.jp フィードをキーワードフィルタリング（AI/tech 関連のみ通過）
- Publickey フィードを `機械学習・AI` カテゴリ付き記事のみにフィルタリング
- 最新 30 件を RSS 2.0 (`public/merged.xml`, `public/news.xml`) として出力
- タイトル先頭に `"[feed_name]"` を付与

## ファイル構成

- `feeds.yml`: 総合版フィード一覧（`name`, `url`）
- `feeds_news.yml`: Qiita / Zenn を除いたニュース版フィード一覧（`name`, `url`）
- `blacklist.txt`: 除外URL prefix一覧（1行1ルール）
- `bin/main`: 統合RSS生成の実行エントリ
- `lib/*.rb`: フィルタ/ローダ/統計などのライブラリ本体
- `lib/fusion_rss/*`, `lib/feed_source/*`, `lib/feed_catalog/*`: ドメイン別の実装詳細
- `lib/filter/*`: BlackList / GithubReleaseFilter / GihyoFilter / PublickeyFilter の実装
- `public/merged.xml`: 生成される統合RSS
- `public/news.xml`: Qiita / Zenn を除いたニュース版RSS
- `public/index.html`: Pages 用案内ページ
- `.github/workflows/build-and-deploy.yml`: 2時間毎実行 + Pages デプロイ
- `.github/workflows/tests-and-lint.yml`: テスト・RuboCop の CI

## 必要環境

- Ruby `4.0.10` 以上
- Bundler

## セットアップ

```bash
bundle install
```

## ローカル実行

```bash
bundle exec ruby bin/main
```

実行後に以下が生成・更新されます。

- `public/merged.xml`
- `public/news.xml`

## テスト

テストコードは `test/` ディレクトリにあります。

一括実行:

```bash
bundle exec ruby -Itest test/all.rb
```

個別実行:

```bash
bundle exec ruby -Itest test/feed_test.rb
bundle exec ruby -Itest test/fusion_rss_test.rb
bundle exec ruby -Itest test/fusion_rss_batch_duplicate_test.rb
bundle exec ruby -Itest test/fusion_rss_unstable_filter_test.rb
bundle exec ruby -Itest test/feed_catalog_test.rb
bundle exec ruby -Itest test/feed_source_test.rb
bundle exec ruby -Itest test/black_list_test.rb
bundle exec ruby -Itest test/filter_test.rb
bundle exec ruby -Itest test/github_release_filter_test.rb
bundle exec ruby -Itest test/gihyo_filter_test.rb
bundle exec ruby -Itest test/publickey_filter_test.rb
bundle exec ruby -Itest test/stats_test.rb
```

## RuboCop

静的解析は RuboCop で実行できます。

```bash
bundle exec rubocop
```

- RuboCop のキャッシュは標準の `.rubocop_cache/` を使用します（`.gitignore` 済み）。

## 設定方法

### `feeds.yml` / `feeds_news.yml`

```yaml
feeds:
  - name: TechCrunch
    url: https://techcrunch.com/feed/
  - name: Example
    url: https://example.com/rss.xml
```

- `name`: 出力RSSのタイトル先頭に付く表示名（`[name]`）
- `url`: RSS/Atom フィードURL

### `blacklist.txt`

```txt
# 1行1ルール
https://qiita.com/some_user
https://example.com/ads/
```

- 空行と `#` コメントは無視
- 記事URLがいずれかの行で `start_with?` なら除外

## 出力仕様（MVP）

- 出力先: `public/merged.xml`, `public/news.xml`
- 形式: RSS 2.0
- 件数: 最大 30 件（新しい順）
- `title`: `"[feed_name] {original_title}"`
- `link`: 元記事 URL
- `guid`: `link` と同じ URL
- `pubDate`: 元フィードの日時（無い場合は取得時刻で補完）

## GitHub Actions / GitHub Pages

### トリガー

- `push`（`main`）
- `schedule`（2時間毎 `0 */2 * * *`）
- `workflow_dispatch`（手動実行）

### 初回設定（重要）

`actions/configure-pages` を使うため、リポジトリで GitHub Pages を有効化してください。

1. GitHub リポジトリを開く
2. `Settings` → `Pages`
3. Source / Build and deployment を `GitHub Actions` にする

その後、workflow を再実行すると Pages デプロイが通ります。

## 公開URL

- サイト: `https://<USER>.github.io/<REPO>/`
- RSS: `https://<USER>.github.io/<REPO>/merged.xml`
- News RSS: `https://<USER>.github.io/<REPO>/news.xml`

このリポジトリ（`ledsun/rss-fusion`）の例:

- `https://ledsun.github.io/rss-fusion/`
- `https://ledsun.github.io/rss-fusion/merged.xml`
- `https://ledsun.github.io/rss-fusion/news.xml`

## トラブルシュート

### `cannot load such file -- rss`

Ruby 4 系では `rss` が別gem扱いの環境があるため、`Gemfile` に `gem "rss"` を追加済みです。`bundle install` 後に `bundle exec` で実行してください。

### 一部フィード取得に失敗する

仕様です。フィード単位の失敗はログ出力のみで継続し、取得できたフィードだけで `merged.xml` を生成します。

### Pages デプロイで `Get Pages site failed` / `Not Found`

Pages 未有効化が原因です。`Settings > Pages` で `GitHub Actions` を有効化してから再実行してください。

## ライセンス

MIT License（`LICENSE` を参照）
