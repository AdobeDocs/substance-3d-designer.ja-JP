---
source-git-commit: cf20f309f28927258bf28a9cef3123650eb55c4a
workflow-type: tm+mt
source-wordcount: '795'
ht-degree: 0%
---
# AGENTS.md

このファイルは、AIエージェントおよびコードアシスタントのリポジトリガイダンスの共有ソースです。

## Substance 3D Designerドキュメント

このレポジトリーには、[Adobe Experience League](https://experienceleague.adobe.com/docs/substance3d-designer.html?lang=en)に公開されたマークダウンで作成されたSubstance 3D Designerのドキュメントが含まれています。 アプリケーションのビルド手順はありません。 小さなPythonオーサリングユーティリティとその単体テストがコンテンツと一緒に含まれています。

## リポジトリ構造

* `help/` – ドキュメントページ、再利用可能なインクルード、およびメディア。
* `help/guide/TOC.md` – 目次。 ページエントリはリポジトリルート相対リンク(`/help/...`)を使用します。グループ化エントリは、セクションアンカー付きのプレーンラベルである場合があります。 `TOC.md`にはページツリーメタデータ(`user-guide-title`、`breadcrumb-title`、`nudge`)も含まれています。
* `help/assets/` – アイコンとテンプレートを含む共有アセット、および従来の画像。 使用しているページの`.resources`フォルダーではなく、新しいページ固有のメディアに移動します。共有アセットとその参照を保持します。
* `help/learning-tutorials/essentials/glossary/glossary.md` – 用語集で、アルファベット順に整理され、文字の見出しのアンカーが付いています（`#a`や`#m`など）。
* `help/_includes/snippets.md` — `{{sample-<slug>}}`で参照されるサンプルカタログ行を含む再利用可能なスニペット。
* `metadata.md` – リポジトリレベルの前付（クラウド/ソリューション/製品ID、`git-repo`など） これは`TOC.md`ごとに継承されます。 リポジトリ全体のメタデータの変更にのみ編集します。ページ固有のメタデータは、ページ自体の前付に属します。
* `redirects.csv`、`linkcheckexclude.json`、`markdownlint_custom.json`、`pipeline.opts` – 公開パイプライン構成（リダイレクト、リンク確認例外、lintルールのオーバーライド、パイプラインオプション）。
* `.agents/skills/` — Experience Leagueマークダウンページおよびノード参照ページのリポジトリローカルオーサリングスキル。
* `scripts/generate-sample.py` – サンプルスニペットを追加または置換し、そのカタログ参照を挿入し、そのダウンロードとイラストをカタログのresourcesフォルダにコピーするPythonユーティリティです。
* `tests/test_generate_sample.py` – サンプルジェネレーターの単体テストです。
* `fix-image-names.py` — `help/assets`画像の名前をかっこで囲んだサフィックス（`foo(1).png` → `foo_1.png`など）に変更し、すべてのMarkdown参照を一致するように書き換える1回限りのユーティリティです。 通常のワークフローには含まれません。このようなファイル名が再び表示された場合にのみ手動で実行してください。

## フォルダー/目次の命名規則

目次ラベルからパスを取得するのではなく、既存のセクションのフォルダーレイアウトに従います。 既存のディレクトリの中には、短縮名や履歴名を使用するものや、セクションフォルダー内に直接存在するページもあります。

* 新しいスタンドアロンページは通常、`<page-name>/<page-name>.md`を使用し、ケバブ文字の名前が付けられます。
* ノード参照ページでは、以下で説明するノードごとのフォルダ命名規則が使用されます。
* `<md-file-name>.resources/`のマークダウンファイルの横に、ページ固有のメディア（画像、GIF、ビデオ）が表示されます。

ナビゲーション可能なページを追加または移動する場合、`help/guide/TOC.md`と影響を受ける内部リンクを一緒に更新します。 再利用可能なインクルードはナビゲーションページではありません。 既存の発行済みページのパスを変更するときは、`redirects.csv`をオンにします。

## ノードのリファレンスページ

ノードライブラリツリー（例： `help/compositing-graphs/nodes-reference-for-com/node-library/<category>/<node>/<node>.md`）は、独自の一貫したレイアウトを持つ個別のページ型です。つまり、icon/description HTMLテーブルの後に、アンカーされた`## Inputs` / `## Outputs` / `## Parameters`テーブル(`#inputs`/`#outputs`/`#parameters`)と`## Examples`ギャラリーが続きます。 以下の通常のコンテンツページブロックではなく、`.../texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md`をモデルにした&#x200B;**最小**&#x200B;前付（`title` + `description`のみ）を使用しています。 埋め込みメディア（アイコン、サンプル画像/GIF）は、ページの横にある兄弟`<node-name>.resources/`フォルダーに配置され、比較的参照されます。 完全なオーサリングテンプレートには`generate-node-documentation`スキルを使用してください（存在する場合）。

## ページの前付

タスクでメタデータの変更が必要な場合を除き、既存のページの前付を保持します。 新しいページは`title`と`description`のみを使用できます。多くの通常のコンテンツページでは、このレガシーブロックが保持されます。

```yaml
---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/<section>/<page>.html"
breadcrumb-title: ""
description: <one/two sentence SEO description>
helpx_creative_field: ""
helpx_description: Designer > <Section> > <Page>
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: <Page title>
user-guide-description: ""
user-guide-title: ""
---
```

`description`を正確かつ簡潔に保ちます。SEO/検索スニペットに使用されます。

## コンテンツオーサリングルール

* 英語は真実の源である。他の言語はすべて、そこから移動される。
* 他のドキュメントページへのリンクはすべて&#x200B;**相対**&#x200B;リンクにする必要があります。外部リソースへのリンクはすべて&#x200B;**絶対**&#x200B;リンクにする必要があります。
* コンテンツは、GitHubフレーバーのマークダウンで、Experience Leagueのカスタム拡張機能/gotchasを使用して書かれています。[こちら](https://experienceleague.adobe.com/ja/docs/contributor/contributor-guide/writing-essentials/markdown)で文書化されています。 `help/`の下のページを編集する前に`.agents/skills/write-experience-league-markdown/SKILL.md`を読み取ってください。ノード参照の変更については`.agents/skills/generate-node-documentation/SKILL.md`も読み取ってください。
* 送信されたすべての変更は、CIで自動化されたリンクチェックとリンク検証を通じて処理されます（以下を参照）。ルールが適用される、またはリンクを修正する必要があると仮定する前に、`markdownlint_custom.json`と`linkcheckexclude.json`を確認してください。

## 検証/CI

* `.github/workflows/validate-articles.yml`は、`main`を対象とするPRで実行され、`main`にプッシュされ、手動配布および`retest`を含むPRコメントを送信します。共有された`Adobe-Enterprise-Docs/workflows`再利用可能なワークフローを呼び出して、マークダウンをlintし、リンクを検証します。 このリポジトリには、公開検証に対応するローカルのスクリプトはありません。CIはこれらのチェックの信頼できる情報源です。
* サンプルジェネレータに対する変更については、リポジトリのルートから`python3 -m unittest discover -s tests -p 'test_generate_sample.py'`を実行してください。 ジェネレーターとそのテストにはPyYAML (`import yaml`)が必要です。依存関係マニフェストがありません。 これらのテストは、記事検証ワークフローとは別のものです。
* `.github/workflows/mirror.yml`は、プッシュ時に公開リポジトリに`main`をミラーリングします。これはインフラストラクチャであり、コンテンツの変更が反映される必要はありません。
* `markdownlint_custom.json`は、共有されている`markdownlint.json`ルールセットを拡張し、Experience LeagueのカスタムMarkdown拡張機能（インラインHTML、非標準の強調など）と競合するいくつかのルール(MD005、MD007、MD018、MD032、MD033、MD034、MD037、MD040)を無効にします。 これらの無効なルールを満たすためにコンテンツを「修正」しないでください。
* `linkcheckexclude.json`は、リンクチェッカーがスキップするリンクパターン（現在`example.com`/`example-end.com`）をホワイトリストに登録します。

## 作業中の規則

* これはリリースノート重視のドキュメントです。リリースノートは`help/release-notes/`下にあり、バージョンごとに1つのフォルダー（例： `version-16-0`）に加えて、`all-changes`および`old-versions`のアグリゲーションページに格納されます。 新しいリリースを追加する場合は、既存のバージョンフォルダーにテンプレートとして従います。
* ユーティリティを使用してサンプルを追加するには、`python3 scripts/generate-sample.py <sample.yml>`を実行します。 YAMLには空でない文字列フィールド`Title`、`File` （`.sbs`または`.zip`）、`Description`、`Illustration` （`.png`、`.jpg`、または`.jpeg`）、および`Minimum version` (`<int>.<int>.<int>`)が必要です。 アセットのパスは、YAMLファイルに対する相対パスとして解決されます。 既存のサンプルまたはアセットを置き換える前に、ユーティリティのプロンプトが表示されます。
* サンプル定義を`help/_includes/snippets.md`に、参照を`help/learning-tutorials/all-samples/all-samples.md`に、アセットを`all-samples.resources/`ディレクトリに同期して保持します。 `<!-- sample-item -->`挿入マーカーを保持します。
