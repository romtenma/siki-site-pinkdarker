# にじげんピンクダーク サイトプラグイン（Siki）

Siki で [にじげんピンクダーク（PinkDark）](https://pinkdarker.com/) のトピックを閲覧し、レスといいねを書き込むためのサイトプラグインです。トピックの作成と画像のアップロードはできません。

> **注意**: サイトプラグインは Siki 本体と同じ権限で動作します。このプラグインが通信する先は pinkdarker.com だけです。ファイル操作や子プロセスの起動はしません。

## 導入

Siki の「設定 › プラグイン › サイトプラグイン」の「登録一覧」から「にじげんピンクダーク」を導入します。

以前の Siki に内蔵されていた PinkDark の対応は、このプラグインに置き換わりました。内蔵の対応で保存したログは、そのまま開けます（最初に開いたときにトピック全体を読み直します）。

閲覧にログインは要りません。書き込むときは、スレッドのログインのメニューから PinkDark にログインします（Siki のブラウザで `https://pinkdarker.com/login` を開きます。ログインの状態は Cookie の `_t` で確かめます）。

## 書き込むもの

書き込みは、利用者が Siki で書き込みやいいねの操作をしたときだけ行います。送る先と項目は次のとおりです。どちらも、先に `GET https://pinkdarker.com/session/csrf.json` でサイトのトークンを読み、`X-CSRF-Token` に付けます。

| 操作 | 送る先 | 送る項目 |
| --- | --- | --- |
| レス | `POST https://pinkdarker.com/posts` | 本文（`raw`）、トピック（`topic_id`）、返信先（`reply_to_post_number`。本文が `>>番号` で始まるときだけ）、`composer_open_duration_msecs=2000` |
| いいね | `POST https://pinkdarker.com/post_actions` | レスの id（`id`）、`post_action_type_id=2`、`flag_topic=false` |

- 名前とメール欄は送りません（サイトはログインしたアカウントで書き込みます）。
- 本文の先頭の `>>番号` は、サイトの返信先にして本文から外します。そのほかの `>>番号` は文字のまま送ります。
- サイトが返したエラー（本文が短い、連続投稿など）は、その文を Siki のエラーとして表示します。ログインしていないときは、Siki がログインを促します。書き込みがサイトの承認待ちになったときは、そう表示します。
- いいねの数は、サイトの応答の数を表示します。

## 対応する URL

| URL | 開くもの |
| --- | --- |
| `https://pinkdarker.com/`、`/latest` | 最新のトピックの一覧（板 `-`） |
| `https://pinkdarker.com/c/<slug>/<id>`、`/c/<id>` | カテゴリのトピックの一覧（板 `<id>`） |
| `https://pinkdarker.com/t/<slug>/<id>`、`/t/<id>` | トピック |
| `https://pinkdarker.com/t/<slug>/<id>/<番号>` | トピックの指定したレス |

トピックの板は、そのトピックのカテゴリです（以前の内蔵の対応と同じ）。トピックの URL を開くときは、カテゴリを知るためにトピックの情報を一度読みます（一覧に出たトピックは読みません）。ユーザーのページなどは Siki のブラウザで開きます。

## 動作

- 一覧はサイトの JSON（`/latest.json`、`/c/<id>/l/latest.json`）を 3 ページ（90 件）まで読みます。件数はトピックの最後のレスの番号です。最新の一覧のトピックは、そのカテゴリの板で開きます。
- トピックは `/t/<id>.json`（最初の 20 件とレスの id の並び）を読み、残りのレスを id で 50 件ずつ（`/t/<id>/posts.json`）読みます。更新では、保存していない id のレスだけを読みます。
- レスの番号はサイトのレスの番号です。消えたレスは番号を空けたまま「削除」として表示します。サイトのレスの id を Siki のレスの id（`postId`）として持ちます。
- 返信は本文の先頭に返信先の `>>番号` を付けます。同じトピックのレスの引用は `>>番号`、別のトピックの引用はその URL にします。
- 画像は元の画像の URL、動画とリンクはその URL、絵文字は `:名前:` にします。Siki が URL をリンクにします。
- 以前の内蔵の対応で保存したログには、レスの id の代わりにレスの番号が入っているため、最初に開いたときにトピック全体を読み直します。

## 開発

Node.js 20 以降が必要です。

| コマンド | 内容 |
| --- | --- |
| `npm test` | `test/` の試験を実行します。サイトと同じ形の JSON を試験の中で作り、ネットワークには接続しません。 |
| `npm run typecheck` | TypeScript の型を検査します。 |
| `npm run build` | `dist/index.js` を作ります。 |
| `npm run validate` | ビルドしたうえで、package.json と `dist/index.js` を Siki と同じ規則で検査します。 |
| `npm run pack` | 配布用の `release/pinkdarker-<version>.siki-site.zip` を作り、SHA-256 を表示します。 |

`v1.0.0` のようなタグを push すると、GitHub Actions（`release.yml`）が zip を作って Release に添付します。新しい版は、登録一覧（[sikiapp/siki-site-plugins](https://github.com/sikiapp/siki-site-plugins)）の `index.json` の `versions` に追加します。書き込みの宣言（`siki.post`）を変えたときは、登録一覧の `post` も合わせます。

SDK は npm の [`@romtenma/siki-site-plugin-sdk`](https://www.npmjs.com/package/@romtenma/siki-site-plugin-sdk) を使います。プラグインが SDK から使うのは型だけで、`dist/index.js` には `src/index.ts` のコードだけが入ります。書き込み（`siki.post`）を検査できる版の SDK が要ります。

## ライセンス

MIT
