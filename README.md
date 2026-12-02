# haganelego.github.io

Daiju Kanaoka の個人ページ（[Hugo Blox](https://hugoblox.com/) Academic CV テンプレート、英語 / 日本語）。
GitHub Pages に `main` ブランチから自動デプロイされる（`.github/workflows/deploy.yml`）。

## 何が自動で、何が手動か

| 内容 | 更新方法 | 置き場所 |
|---|---|---|
| 論文・受賞・特許 | **自動**。業績データ repo [hagane-lab/lab-achievements](https://github.com/hagane-lab/lab-achievements) から週 1 回生成してコミット（Actions の「Sync achievements」から手動実行も可） | `data/achievements/*.yaml`、`content/publications/<slug>/`、`content/ja/publications/<slug>/`（**手で編集しない**） |
| 自己紹介・所属・経歴・学歴・リンク | 手動で編集して `main` に push | `data/authors/me.yaml`、`data/authors/me_ja.yaml` |
| 業績の見せ方（節の分け方、詳細ページを作る種別、除外、URL） | 手動 | `achievements.yaml` |
| 見出しの文言 | 手動 | `i18n/en.yaml`、`i18n/ja.yaml` |

自動同期に必要な secret は `ACHIEVEMENTS_READ_TOKEN` だけ。Fine-grained personal access token で、Resource owner は hagane-lab、対象は `lab-achievements` のみ、権限は Contents: Read-only、Expiration は No expiration で作る。

## 業績の見せ方を変える（`achievements.yaml`）

```yaml
sections:                     # /publications の節と、lab-achievements の venue_type の対応（表示順）
  journal: [international_journal, domestic_journal]
  international: [international_conference]
  misc: [domestic_conference, workshop]
  preprint: [arxiv]
detail_pages: [journal, international]   # 詳細ページ（index.md + cite.bib）を作る節。トップの Recent Publications はここから最新 5 件
english_page_excludes_japanese: true     # 英語ページでは日本語で書かれた業績を出さない
exclude: []                              # 隠したい record ID
slugs: {pub-000015: kanaoka2023bmvc}     # record ID → URL の上書き
```

- どの節にも書かれていない venue_type（学位論文 `thesis` など）はサイトに出ない。
- 節を増やしたら `i18n/*.yaml` に `pub_<節名>` の見出しを足す。
- トップの表示件数は `content/_index.md` / `content/ja/_index.md` の collection block の `count`。

## ローカルで確認する

業績データは別 repo なので、隣に clone して `pnpm sync` で生成する（Python の依存は [uv](https://docs.astral.sh/uv/) が解決する）。

```bash
# 初回のみ
git clone git@github.com:hagane-lab/lab-achievements.git ../lab-achievements
pnpm install

pnpm sync            # ../lab-achievements から業績ファイルを生成
pnpm dev             # http://localhost:1313/ja/  /en/
pnpm sync:check      # 生成物が最新か確認（差分があれば exit 1、書き込みはしない）
```

clone の場所が違う場合は `ACHIEVEMENTS_ROOT=/path/to/lab-achievements pnpm sync`。
ローカルで生成した差分はコミットしなくてよい（CI が同じものを生成する）。
