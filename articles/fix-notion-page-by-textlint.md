---
title: Notion が Markdown フレンドリーになった？なら textlint で --fix もできるよね？
emoji: ✔️
type: tech
topics:
  - notion
  - textlint
  - markdown
published: false
---

ちょっと前から、Zenn の記事を Notion で作成しようと試行錯誤しています。

今風に Antigravity CLI と MCP やスキルなども試したので「ページを textlint で確認、問題箇所にコメント付ける」「コメントの問題点を解消するよう指示」等もできました。しかし、編集しながら都度確認するとちょっと遅いこともあり、「ページを直接 textlint で確認する機能も欲しい」と思うようになりました。

そんなとき、Notion のページを Markdown として扱う方法を見かけました。

* [Working with markdown content](https://developers.notion.com/guides/data-apis/working-with-markdown-content)
  * [Notion-flavored Markdown format](https://developers.notion.com/guides/data-apis/notion-flavored-markdown)
* [Retrieve a page as markdown](https://developers.notion.com/reference/retrieve-page-markdown)
* [Update a page's content as markdown](https://developers.notion.com/reference/update-page-markdown)

「これを利用すれば Notion のページを textlint で確認しやすくなるのでは」と思いつき、 Notion + textlint 用のコマンドを作成しました。

今回の記事では、作成したコマンドや Notion の Markdown について書いてあります。

## `textlint --fix` とは？

「`textlint --fix` とは？」という疑問があるかもしませんので、コマンドの話へ進む前に少し説明します。

textlint は「主に Markdown で記述されたテキストの内容がルールに沿っているか」を確認してくれるツールです。

* [textlint - pluggable linting tool for natural language | textlint](https://textlint.org/)

そして `--fix` オプションは、機械的に対応可能な問題点を自動修正する機能です。

:::details 以下、空白文字(スペース)関連の問題を自動的に修正している例です。

```plain,text
$ cat -n  samp.md
     1  # `textlint --fix` を試す
     2
     3  あいうえお abcdef エラーにならない行。
     4  あいうえおabcdefエラーになる行。

$ textlint --fix samp.md 

/workspaces/****/samp.md
  4:5   ✔   原則として、全角文字と半角文字の間にスペースを入れます。  ja-space-between-half-and-full-width
  4:11  ✔   原則として、全角文字と半角文字の間にスペースを入れます。  ja-space-between-half-and-full-width

✔ Fixed 2 problems

$ cat -n  samp.md
     1  # `textlint --fix` を試す
     2
     3  あいうえお abcdef エラーにならない行。
     4  あいうえお abcdef エラーになる行。
```

:::

自動修正できる場面は限られますが便利な機能です。しかし、以前の Notion では利用が少し難しい状況でした(Markdown に対して行われた修正をページへ書き戻すのが難しい)。

いまどきは、「`--fix` で対応できない問題の修正もまとめて AI にお願い」できますが、空白文字の修正に AI を使うのも大げさかなという感じでもあります。この部分が今回のコマンドを作った動機の 1 つにもなっています。

## どんなコマンドを作った？

冒頭で触れたように Notion のページを Markdown として扱いやすくなったので、以下のような操作をサポートするための `notion-try` コマンドを作りました。

1. `notion-try` の `page` コマンドでページを Markdown として保存
2. VS Code などのエディターやテキスト処理ツールで Markdown を加工
3. `notion-try` の `update` コマンドで Markdown を使いページを更新

https://github.com/hankei6km/notion-try

主に textlint で `--fix` を使いたいので作りましたが、Notion のページをテキストエディターで扱うような用途にも利用できます。

## Notion のページをテキストエディターで編集してみる

以下は、`notion-try` を使って Notion のページをテキストエディターで編集する例です。今回はページ内コンテンツの編集だけでなく、ユーザーのメンションも試してみます。

まず、装飾やインラインコメントが付いたページを用意します。

![](/images/fix-notion-page-by-textlint/fix-notion-page-by-textlint-1-edb1bc3c.png)
*一般的な Notion のページ(インラインコメント付き)*

上のページを Markdown ファイルとして保存するために `notion-try` の `page` コマンドを使います(保存されるファイル名は `source.md` と `try.md` 固定)。

```shell
notion-try page "<page-id>"
```

:::details 保存すると以下のような Markdown ファイルになります(ID などは一部加工しています)。

```markdown
## Notion のページを Markdown で扱う

1. Markdown として保存
2. 保存した Markdown を編集<span discussion-urls="discussion://<インラインコメント(ディスカッション)へのリンク>">宇</span>
3. Markdown を使った更新

<toggle>
ドキュメント

- [Working with markdown content](https://developers.notion.com/guides/data-apis/working-with-markdown-content)
- [Retrieve a page as markdown](https://developers.notion.com/reference/retrieve-page-markdown)
- [Update a page's content as markdown](https://developers.notion.com/reference/update-page-markdown)
</toggle>

---

<callout icon="💡" color="yellow_bg">
ブロックやリッチテキストを考慮しなくてよいので扱いやすい
</callout>
```

:::

テキストエディターで `try.md` を Markdown ファイルとして編集します。

![](/images/fix-notion-page-by-textlint/fix-notion-page-by-textlint-2-2f13b6cb.png)
*テキストエディターで Markdown として編集(linter の警告が出ますが見なかったことにします)*

:::details ここでは以下のように変更します。

* 見出しの下に文章追加
* トグル内のリストに項目追加
* コールアウトの色を変更
* ユーザーをメンション

```markdown
## Notion のページを Markdown で扱う
Markdown を使った Notion ページの処理の流れは以下の通りです。

1. Markdown として保存
2. 保存した Markdown を編集<span discussion-urls="discussion://<インラインコメント(ディスカッション)へのリンク>">宇</span>
3. Markdown を使った更新

<toggle>
ドキュメント

- [Working with markdown content](https://developers.notion.com/guides/data-apis/working-with-markdown-content)
  - [Notion-flavored Markdown forma](https://developers.notion.com/guides/data-apis/notion-flavored-markdown)
- [Retrieve a page as markdown](https://developers.notion.com/reference/retrieve-page-markdown)
- [Update a page's content as markdown](https://developers.notion.com/reference/update-page-markdown)
</toggle>

---

<callout icon="💡" color="green_bg">
ブロックやリッチテキストを考慮しなくてよいので扱いやすい
</callout>

<mention url="user:<ユーザーの ID>">hankei6km</mention> こんにちは
```

:::

編集した Markdown ファイル(`try.md`)を使ってページを更新するには `notion-try` の `update` コマンドを使います。

```shell
notion-try update "<page-id>"
```

コマンドを実行すると Notion 上のページが以下のように更新されます。

![](/images/fix-notion-page-by-textlint/fix-notion-page-by-textlint-3-9f9484ce.png)
*Markdown で更新されたページ*

このとき、見た目の変化のほかに、以下のような挙動も確認できます。

* Notion 側ではページと Markdown の差分を確認しながら更新するので、内部の情報(各ブロックの ID や状態等)はできるだけ保たれるようになっている
  * ページのバージョン履歴も変更があった部分だけを検出している
* インラインコメント(ディスカッション)へのリンクは `<span>` タグによって保持されているので、コメントしている位置がズレても追従する
* (ユーザー ID を事前に取得する必要はあるが)ユーザーのメンションも `<mention>` タグにより行われ、通知もされる

また、文法的に影響のない空行の追加などは許容されるようなので、「うっかりフォーマッターで整形してしまった」という場合でも大体は大丈夫そうです(しない方が良いですが)。

このような感じで、Notion のページを Markdown として手軽に編集できるようになっています。また、今回の本筋から少し外れますが、更新用 API にはいくつかコマンドがあるので、面白い使い方もできそうです。

:::details 以下は、特定のセクションにカウントを追加していくスクリプトの例です(各種エスケープを考慮してないので実際の利用には注意が必要です)。

```shell
updatePage() {
    local payload
    payload="$(jq -n \
        --arg content "カウント = <code>${1}</code>" \
        --arg anchor "## ここに追加していく" \
        '{
            "type": "insert_content",
            "insert_content": {
                "content": $content,
                "position": {
                    "type": "after_content",
                    "anchor": $anchor
                }
            },
            "version": "v2",
            "allow_async": true
        }')"

    curl --request PATCH \
        --url "https://api.notion.com/v1/pages/${PAGE_ID}/markdown" \
        --header "Authorization: Bearer ${NOTION_TOKEN}" \
        --header "Content-Type: application/json" \
        --header "Notion-Version: 2026-12-01" \
        --data "${payload}"
}

for count in $(seq 1 10); do
    updatePage "${count}"
done
```

![](/images/fix-notion-page-by-textlint/fix-notion-page-by-textlint-4-7b54fcc2.png)
*スクリプトによりカウントを追加したセクション*

:::

ただし、良いことばかりでもありません。「Notion の Markdown は独自に拡張されている」ため利用するツールによっては相性問題も出てきます。

## Notion-Flavored Markdown にもクセはある

ここまで「Notion の Markdown」のように記述していましたが、正しくは「[Notion-Flavored Markdown format](https://developers.notion.com/guides/data-apis/notion-flavored-markdown)」と呼ぶそうです[^v2]。

[^v2]: Notion の Markdown は `v1` と `v2` があり、2026-12-01 に Notion-Flavored Markdown format(`v2`) へ移行しました。この記事では `v2` 前提に記述しています。

そして、Flavored というくらいなので、記述方法にはわりとクセがあります。具体的には「独自 HTML で表現しようとする」点が特徴的です。

たとえば、トグルは `<details>` と `<summary>` を使いそうですが `<toggle>` で表現されます。

```html
<toggle heading="h2">
見出し付きのトグル

コンテンツは空行の後に記述される。
</toggle>
```

他には「インラインコードをバッククォートではなく `<code>` で囲む」「特定の状況でだけ HTML タグを使う」等もあります。以下は、見出しへ背景色を指定したときに取得される Markdown の例です。

```html
## 普通の 2

<h3 color="blue_bg">
背景色付きの 3
</h3>

#### 普通の 4
```

また、先ほどの例で編集した Markdown ファイルからわかるように、独自の機能や要素のリンク関連も HTML タグになります。これは、文法を理解している MCP などでは都合よいのですが[^notion-mcp]、予想外なところで処理へ影響することもあります(textlint がこれに影響されます)。

以下は、`</span>` が文末にあるときの textlint の確認結果です(ページにインラインコメントを付けると `<span>` が追加されます)。

```html
$ echo 'これはエラーになるはず' | textlint --stdin --stdin-filename 'paragraph.md' && echo '!!! エラーにならない !!!'

paragraph.md
  1:11  error  文末が"。"で終わっていません。
理由: 句点は文の境界を明確にし、読み手の理解を助けます
修正: 適切な文末表現で文を完結させ、句点を追加してください
例: 「〜です。」「〜ます。」「〜でした。」など  ja-technical-writing/ja-no-mixed-period

✖ 1 problem (1 error, 0 warnings, 0 infos)

$ echo 'これはエラーに<span>なるはず</span>' | textlint --stdin --stdin-filename 'paragraph.md' && echo '!!! エラーにならない !!!'
!!! エラーにならない !!!
```

これ自体はおそらくは textlint の仕様通りなのですが(装飾用の `*` が文末にあっても同様)、書き手の意図とは関係無く、コメント追加で挙動が変わるのは避けたいところです。

[^notion-mcp]: AI エージェントから Notion MCP 経由でページを操作している場合、これらの表現が役に立ちます。例「インラインコメントで指摘されている内容でページを修正」などの指示をできる。

このように、「Markdown とは言ってもクセが強めかな」という感じなので、利用したいツールやライブラリによっては少し細工が必要になってきます。

::::message

Antigravity に「ページの編集とダウンロード」を試しまくってもらいました。

クセの傾向を確認するため、最初は手動で「ページの編集とダウンロード」を繰り返し確認していましたが、「これは AI エージェントにお願いした方がよいのでは」と気が付きました。

ということで、AI エージェントの波に乗り遅れそうな私も、Antigravity CLI + Notion MCP で試しまくってもらいました。

無料枠を 70% くらい消費されましたが、前述の「見出しブロックに色を付けると HTML タグを使う」は作業報告を見て気が付きました。「AI エージェントってすごい」と思いました。

:::details 全体の作業報告などは結構な量になったので、とりあえずスクリーンショットのみ貼っておきます。

***

![](/images/fix-notion-page-by-textlint/fix-notion-page-by-textlint-5-f01eae00.png)
*人間が記述した作業指示のページ*

***

![](/images/fix-notion-page-by-textlint/fix-notion-page-by-textlint-6-40b26b4f.png)
*Antigravity が編集とダウンロードに使ったページ(作業完了後の状態)*

***

![](/images/fix-notion-page-by-textlint/fix-notion-page-by-textlint-7-5ff9860d.png)
*Antigravity がまとめた作業報告のページ*

![](/images/fix-notion-page-by-textlint/fix-notion-page-by-textlint-8-589db70e.png)
*報告の一部抜粋*

:::

::::

## textlint と組み合わせる

上記のように、textlint で Notion のページを確認する場合、Notion-Flavored Markdown そのままだと難しいことがわかりました。そこで、取得した Markdown に少しだけ細工を行う機能を `notion-try` に追加しました。

リポジトリの `README.md` にある[スクリプトと設定](https://github.com/hankei6km/notion-try/tree/main#textlint-%E3%81%A8%E3%81%AE%E9%80%A3%E6%90%BA)を利用すると、相性問題をある程度解消した状態で textlint を実行、結果をページのコメントとして追加します[^comment-api]。

![](/images/fix-notion-page-by-textlint/fix-notion-page-by-textlint-9-de23ec33.png)
*textlint で確認後、問題のある個所をページコメントとして追加*

また、`--fix` オプションを指定すると、textlint による自動修正の結果も Notion のページに反映されます。

ただし、見出しに色指定したときの HTML タグ利用などには対応していないので、文字装飾が増えると未対応な部分が目立つと思います。

このような感じで、取りこぼしもそれなりにありますが、個人的にはとりあえず満足できています。

:::message

Notion-Flavored Markdown をコードで処理するときにハマったところについて。

Markdown を TS/JS で扱うときは [mdast ](https://github.com/syntax-tree/mdast)を利用しているので今回も同じようにしていたのですが、エスケープと HTML タグの扱いにかなり違いありました。たとえば、構文木を作って Markdown へ再変換するだけでも、インラインコードや数式に想定外のバックスラッシュが追加されてしまいます。

対応として今回は [mdast ](https://github.com/syntax-tree/mdast)の構文木を作った後、各 Node の Position 情報(Markdown 文字列内でのタグの位置など)を使い、直接 Markdown 文字列を操作しています。文字列での操作はちょっと危ないので、できれば避けたい方法ではあります。

Notion-Flavored Markdown を扱うときは「必要な箇所を部分的に整形できる」ライブラリを選ぶと悩まずに済むかもしれません(どのようなライブラリがよいかは何とも言えませんが…)。

:::

[^comment-api]: できれば、問題のある箇所に直接インラインコメントを付けたかったのですが、コメント用 API は機能が少ないのであきらめました。MCP のツールでは細かく制御できるので「どうしても」と言う場合はエージェントなどからの利用が現実的です。

## おわりに

Notion のページを Markdown として扱いやすくなっていたので、ページを textlint で確認するためのコマンド(`notion-try`)を作ってみました。この記事を作成するときにも使ってみましたが、「Notion のページに `textlint --fix` できるのは楽だよね」というのを実感しています。

そして、`notion-try` とは別に [Notion のページを Zenn 記事として保存するコマンド](https://github.com/hankei6km/notion4writer/tree/main/packages/notion4writer-cli)も作っているので、記事作成環境の移行はそれなりに進んでいるのですが…。

Notion のフリープランは制限が厳しくなるという話も聞こえてきたので、このまま進めていくか少し悩んでいる最中だったりもします。
