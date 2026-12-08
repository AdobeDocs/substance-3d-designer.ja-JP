---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/interface/the-graph-view/node-finder.html"
breadcrumb-title: ""
description: ノードファインダーを使用すると、グラフ内のノードをすばやく検索して見つけることができ、効率的に移動できます。
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Node finder
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: ノードファインダー
user-guide-description: ""
user-guide-title: ""
source-git-commit: e211d53716b280fb2d5681d7802047294efff6a8
workflow-type: tm+mt
source-wordcount: '1286'
ht-degree: 0%
---

# ノードファインダー

![ノードファインダーツールバー](node-finder.resources/node-finder-toolbar.png "ノードファインダーツールバー")

ノードファインダーツールを使用すると、テキストクエリを使用して&#x200B;**ノードおよび変数の検索**&#x200B;を実行できます。\
クエリに一致しないすべてのノードがグレー表示され、結果が表示されなくなります。

クエリは次のいずれかの条件に一致します。

* インスタンス化によって参照されているグラフの&#x200B;**識別子**
* ノードパラメーター関数で使用される表示されるパラメーターまたは変数の&#x200B;**識別子**
* ノードの&#x200B;**UID** （一意の識別子）
* ノードの&#x200B;**ラベル**

検索は[グラフインスタンス](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)を繰り返しトラバースできるため、ノードおよび変数を[サブグラフ](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)全体で検索できます。\
検索する用語が正確にわからない場合は、あいまいな検索オプションを使用してクエリに許容値を適用できます。

## インターフェイス

グラフビューでは、ノードファインダーはメインツールバーの右端にあります。\
**Ctrl + F** (Windows) / **Cmd + F** (macOS)を押して、Node Finderツールバーのクエリフィールドにフォーカスを設定し、検索を開始します。

**トラバースグラフを検索します**。 つまり、次の操作でグラフを開くと、検索がアクティブなままになります。

* インスタンス化:コンテキスト内の参照を開く(Ctrl+E / Cmd+E) （*注：*&#x200B;コンテキスト内のグラフ編集は、編集/環境設定/グラフで有効にする必要があります）
* ピクセルプロセッサー：機能を編集(Ctrl+E/Cmd+E)
* バリュープロセッサー：機能を編集(Ctrl+E/Cmd+E)
* FX-Map:FX-Mapグラフを編集(Ctrl+E/Cmd+E)
* ノードパラメータ：関数の編集

![ノードファインダー：検索中のグラフの探索](node-finder.resources/node-finder-traversal.gif "ノードファインダー：検索中のグラフの探索"){zoomable="yes" align="center"}

### クエリ

![ノードファインダークエリフィールド](node-finder.resources/node-finder-query-field.png "ノードファインダークエリフィールド")

このフィールドに検索語を入力すると、矢印ボタンにより、現在のコンテキストで使用可能な変数の一部を含むクエリ候補のリストが開きます。

実行できるクエリの詳細については、以下の[クエリの検索](#search-query)セクションを参照してください。

### ノードタイプ

![ノードの種類](node-finder.resources/node-finder-node-types.png "ノードの種類")このボタンを使用すると、検索結果をフィルター処理して、特定の種類のノードのみを保持できます。

すべてのインスタンス化はノードの&#x200B;*同じ型*&#x200B;で、実際には&#39;instance&#39;型ですが、アトミックノードはそれぞれ独自の型です。

+++ グラフの種類

このリストは、現在のグラフの種類に応じて変化します。

<table>
<tr style="border: 0;">
<td width="40%" style="border: 0;" align="center">

![ノードの種類（合成）](node-finder.resources/node-finder-types-compositing.png "ノードの種類（合成）"){align="center"}

*グラフを合成するためのノードの種類*

</td>
<td width="40%" style="border: 0;" align="center">

![ノードの種類（関数）](node-finder.resources/node-finder-types-function.png "ノードの種類（関数）"){align="center"}

*関数グラフのノード型*

</td>
<td width="20%" style="border: 0;" align="center">
</td>
</tr>
</table>

+++

+++ ノードの種類で検索しています

![ノードファインダー： &#39;レベル&#39;の種類で検索（合成）](node-finder.resources/node-finder-compositing-levels.png "ノードファインダー： &#39;レベル&#39;の種類で検索（合成）"){zoomable="yes"}\
*グラフで&#39;Levels&#39;ノード型を検索しています*

![ノードファインダー： &#39;スウィズル浮動小数3&#39;の種類（関数）で検索](node-finder.resources/node-finder-functions-swizzle.png "ノードファインダー： &#39;スウィズル浮動小数3&#39;の種類（関数）で検索"){zoomable="yes"}\
*Substance関数グラフで&#39;スウィズル浮動小数3&#39;ノード型を検索しています*

+++

### 検索オプション

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

<b>検索オプションボタン![](node-finder.resources/node-finder-search-options.png)</b>をクリックすると、検索に使用する設定の一覧が開きます。この一覧の表示と非表示を切り替えることができます。

これらのオプションについて詳しくは、以下の「検索オプション」セクションを参照してください。

</td>
<td width="30%" style="border: 0;" valign="top">

![ノードファインダー検索オプション](node-finder.resources/node-finder-search-options-open.png "ノードファインダー検索オプション"){zoomable="yes"}

</td>
</tr>
</table>

## 検索クエリ

ノードを検索するには、次に示すノードプロパティに対してテキストクエリが照合されます。

>[!NOTE]
>
> クエリは、次の点に注意して入力する必要があります。
> 
> * 検索では、大文字と小文字は区別されません。 例：「マイノードラベル」と「マイノードラベル」は同じ結果を返します。
> * クエリの前後の空白は無視されます。
> * 同じグラフで同時に複数のクエリを実行することはできません。 例：「レベルぼかし」は「レベル」と「ぼかし」の両方のノードと一致しません。 同様に、論理演算子もサポートされていません。

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### インスタンス識別子

[インスタンス化](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)は、参照しているグラフの<b>識別子</b>を使用して検索できます。

</td>
<td width="30%" style="border: 0;" valign="top">

![ノードの検索： グラフ 識別子で検索](node-finder.resources/node-finder-functions-identifier.png "ノードの検索： グラフ 識別子で検索"){zoomable="yes"}\
*画像をクリックして拡大*

</td>
</tr>
</table>

+++ エクスプローラーの識別子

グラフは、エクスプローラーの識別子別に一覧表示されます。

![エクスプローラー:パッケージの内容](node-finder.resources/explorer-package-simple.png "エクスプローラー:パッケージの内容"){zoomable="yes"}

+++

+++ インスタンス化のツールヒントの識別子

インスタンス化のツールチップには、参照されるグラフの識別子が表示されます。

![インスタンス化のツールヒントのグラフ識別子](node-finder.resources/node-finder-compositing-identifier.png "インスタンス化のツールヒントのグラフ識別子"){zoomable="yes"}

+++

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### 表示されるパラメーターと変数

[表示されるパラメーター](../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)の識別子またはその他の変数は、直接検索できます。

</td>
<td width="30%" style="border: 0;" valign="top">

![ノードファインダー：ノード変数](node-finder.resources/node-finder-compositing-variable.png "ノードファインダー：ノード変数"){zoomable="yes"}\
*画像をクリックして拡大*

</td>
</tr>
</table>

+++ クエリの候補

クエリフィールドを展開すると、候補のリストが表示されます。

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

これらの変数には、現在のグラフの種類で使用可能な[組み込み変数](../../../function-graphs/variables/system-variables/system-variables.md)と、グラフの表示されるパラメーターの識別子が含まれます。

</td>
<td width="30%" style="border: 0;" valign="top">

![ノード検索クエリの提案](node-finder.resources/node-finder-available-query-suggestions.png "ノード検索クエリの提案"){zoomable="yes" align="center"}\
*画像をクリックして拡大*

</td>
</tr>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

表示されるパラメーターの識別子は、[Substanceグラフのプロパティ](../../../compositing-graphs/graph-parameters/graph-parameters.md)で直接コピーまたは編集することもできます。

</td>
<td width="30%" style="border: 0;" valign="top">

![ノードファインダー： 表示されるパラメーター](node-finder.resources/node-finder-compositing-exposed-parameter.png "ノードファインダー： 表示されるパラメーター"){zoomable="yes"}\
*画像をクリックして拡大*

</td>
</tr>
</table>

+++

+++ コンソールの警告/エラーからの変数の検索

グラフで使用される<b>変数</b>によって発生するエラーまたは警告がノードにある場合、<b>Windows >コンソール</b>に移動して、変数を含む完全なエラー/警告メッセージを表示します。 次に、この変数をコピーしてNode Finderのクエリフィールドに貼り付けると、問題の原因となっているノードをすばやく見つけることができます。

また、任意のテキストエディターを使用して、SBSファイルのXMLデータから変数を直接コピーすることもできます。

![ノードファインダー：コンソールの警告/エラーから変数を検索](node-finder.resources/node-finder-console-identifier.png "ノードファインダー：コンソールの警告/エラーから変数を検索"){zoomable="yes" align="center"}

+++

+++ ノードの取得/設定

ノードを含むグラフ内の変数を検索すると、[Get](../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md)または[Set](../../../function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence/using-the-set-sequence-nodes.md) 表示されるパラメーターが、その変数を使用しているすべてのノードが強調表示されます。

![ノードファインダー：変数を検索すると、それを使用しているGetノードに一致します](node-finder.resources/node-finder-exposed-parameter-01.gif "ノードファインダー：変数を検索すると、それを使用しているGetノードに一致します"){zoomable="yes" align="center"}

+++

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### ノードUID

グラフ内の各ノードには、そのノードの検索に使用できる一意の識別子番号(UID)があります。

</td>
<td width="30%" style="border: 0;" valign="top">

![ノード検索： UIDで検索](node-finder.resources/node-finder-compositing-uid-search.png "ノード検索： UIDで検索"){zoomable="yes"}\
*画像をクリックして拡大*

</td>
</tr>
</table>

+++ ノードのUIDのコピー

ノードのUIDは、コンテキストメニューからクリップボードにコピーできます。

この操作により、UIDが次の形式でコピーされます： `uid=1234567890`

![ノードの検索：ノードUIDアクションのコピー](node-finder.resources/node-finder-compositing-uid-copy.png "ノードの検索：ノードUIDアクションのコピー"){zoomable="yes"}

+++

+++ コンソールからのノードUIDの検索に関する警告/エラー

グラフでエラーまたは警告が発生した場合は、Windows/コンソールに移動して、ノードの<b>UID</b>を含む完全なエラー/警告メッセージを表示します。 次に、このUIDをコピーしてNode Finderのクエリフィールドに貼り付けると、問題の原因となっているノードをすばやく見つけることができます。

また、任意のテキストエディターを使用して、SBSファイルのXMLデータからノードUIDを直接コピーすることもできます。

![ノード検索：コンソールからノードUIDを検索しています](node-finder.resources/node-finder-console-uid.png "ノード検索：コンソールからノードUIDを検索しています"){zoomable="yes" align="center"}

+++

### ノードラベル

ノードは、ラベルを使用して検索することもできます。

ファジー検索をオフにして正確なラベルを使用すると、特定のノードの検索が特に効果的です。

## 検索オプション

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

<b>検索オプションボタン![](node-finder.resources/node-finder-search-options.png)</b>をクリックすると、ノードを検索するための<b>再帰的</b>および<b>ファジー</b>モードを切り替えることができます。

両方を同時に有効にすることができます。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![ノードファインダー検索オプション](node-finder.resources/node-finder-search-options-open.png "ノードファインダー検索オプション"){zoomable="yes"}

</td>
</tr>
</table>

### 再帰モード

[サブグラフ](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)を検索し、[グラフインスタンス](../../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)の結果を含めるようにするには、このオプションを有効にします。

コンソールの警告またはエラーメッセージから取得したUIDでグラフを検索する必要がある場合、ノードのトラブルシューティングを行うときには、このオプションが不可欠です。

![ノードファインダー：再帰検索](node-finder.resources/node-finder-recursion-01.png "ノードファインダー：再帰検索"){zoomable="yes" align="center"}

*右側のクエリは、以下のインスタンス化を強調表示しています。これは、左側の参照グラフがそのクエリと一致するためです。*

+++ 例1

![ノードファインダー：再帰検索の例1](node-finder.resources/node-finder-recursion-01.gif "ノードファインダー：再帰検索の例1"){zoomable="yes"}

インスタンス化は、複数のノードがクエリに一致するグラフを参照します。

+++

+++ 例2

![ノードファインダー：再帰検索の例2](node-finder.resources/node-finder-recursion-02.gif "ノードファインダー：再帰検索の例2"){zoomable="yes" align="center"}

「再帰検索」オプションを有効にすると、ピクセルプロセッサーノードがクエリに一致する変数を使用するグラフを参照するインスタンス化が強調表示されます。

+++

### ファジーモード

クエリの正確なスペルがわからない場合、このオプションを使用すると結果で<b>許容範囲</b>が有効になります。

このオプションを使用すると、結果として望ましくない結果が生じる可能性があることに注意してください。

![ノードファインダー：ファジーモード](node-finder.resources/node-finder-functions-fuzzy.png "ノードファインダー：ファジーモード"){zoomable="yes" align="center"}
