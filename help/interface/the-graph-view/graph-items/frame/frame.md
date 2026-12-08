---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/interface/the-graph-view/graph-items/frame.html"
breadcrumb-title: ""
description: Substance 3D Designer グラフビューのフレームを使用してノードを整理し、グループ化することで、見やすくすることができます。
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Frame
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: フレーム
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1717'
ht-degree: 1%
---

# フレーム

<table>
<tr style="border: 0;">
<td width="25.00%" style="border: 0;" valign="top">

![グラフ項目： フレーム](../graph-items.resources/graphatomic_frame.png "グラフ項目： フレーム"){width="200px"}

</td>
<td width="75.00%" style="border: 0;" valign="top">

フレームを使用すると、グラフ内のオブジェクトを視覚的にグループ化し、これらすべてのオブジェクトを簡単に一緒に動かすことで、グラフの読みやすさとレイアウトが向上します。

例えば、フレームに名前や色を付けて、概観したときにグラフの構造がはっきりと見えるようにすることができます。これは、グラフが複雑になるにつれて大きな助けとなります。

また、ノードに注釈を付けて、特定の方法でノードが設定された理由を説明するドキュメンテーションツールとして機能することもできます。

</td>
</tr>
</table>

## 外観

マウスカーソルの位置または選択範囲の一部であるかどうかに応じて、フレームが様々な表示スタイルで表示され、それとどのように相互作用できるかが示されます。

+++ デフォルト

既定では、フレームは&#x200B;**フレームの色**&#x200B;プロパティで選択された色で塗りつぶされた、角が丸い四角形です。 そのカラーの暗いシェードがフレームのアウトラインに適用されます。

**Title**&#x200B;プロパティのタイトルセットは、フレームの左上隅にグレーで表示されます。

![フレーム （既定の状態）](frame.resources/graph-frames-default.png "フレーム （既定の状態）"){width="512px" align="center"}

+++

+++ ポイント時のヘッダー

フレームの上部にマウスポインターを置くと、ヘッダーバーが表示されます。

フレームは、ヘッダーバーまたはそのタイトルをドラッグして移動できます。

![フレーム （ホバーステート）](frame.resources/graph-frames-hover.png "フレーム （ホバーステート）"){width="512px" align="center"}

+++

+++ 選択済み

選択すると、フレームのアウトラインが青でハイライト表示されます。 輪郭が太くなります。

![フレーム （選択されたステート）](frame.resources/graph-frames-selected.png "フレーム （選択されたステート）"){width="512px" align="center"}

+++

## フレームの作成

フレームは、次のいずれかの方法で、任意のグラフの種類に追加できます。

+++ ノードメニュー

グラフビューの&#x200B;**スペースバー**&#x200B;を押して&#x200B;**ノードメニュー**&#x200B;を開き、一覧の[フレーム]をクリックします。

検索フィールドに「`frame`」と入力すると、項目が表示され、より迅速に検索できます。

+++

+++ ショートカット

[環境設定](../../../../interface/preferences-window/preferences-window.md)の「フレーム」項目にキーボードショートカットがマッピングされている場合は、グラフビューにフォーカスがあるときにそのショートカットを押します。

+++

+++ コンテキストメニュー

グラフビューで、任意のオブジェクトまたは空の領域で<b>RMB</b>を押し、「<b>フレームを追加</b>」オプションを選択します。

+++

+++ グラフツールバー

グラフビューツールバーで、<b>ノードパレット</b>の[フレーム]ボタンをクリックします。

+++

+++ ライブラリ

ライブラリで、**グラフ項目**&#x200B;カテゴリを選択し、&#39;フレーム&#39;項目をグラフビューにドラッグアンドドロップします。

+++

### フレームの選択範囲

フレームの作成時にグラフで選択範囲がアクティブになっている場合、そのフレームは、選択されているオブジェクトが完全に含まれるように自動調整されます。

そのため、キーボードショートカットを使用してフレームを作成すると、グラフのコンテンツのフレームがさらに速くなります。

![フレーム:フレーミングの選択範囲](frame.resources/graph-frames_creation.gif "フレーム:フレーミングの選択範囲"){zoomable="yes" align="center"}

>[!TIP]
>
> フレームが作成されると、その「タイトル」プロパティに自動的にフォーカスが移動し、フレームのタイトルをすぐに編集できるようになります。

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### ランダムなカラー

フレームを作成すると、初期設定ではそのカラーがランダムな色相に設定されます。

このビヘイビアーは、[環境設定](../../../../interface/preferences-window/preferences-window.md#graph)の&#x200B;**グラフ**&#x200B;セクションにある「新規フレームの作成時にランダムカラーを使用する」の専用オプションを使用して切り替えることができます。

</td>
<td width="40%" style="border: 0;" valign="top">

![フレーム – ランダムカラー.gif](frame.resources/graph-frames-random-colors.gif){zoomable="yes"}

</td>
</tr>
</table>


## フレームの操作

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

フレームは、タイトルまたはヘッダーバーをドラッグすると<b>パン</b>され、境界線またはコーナーをドラッグすると<b>サイズ変更</b>されます。

この図では、パン（青）とサイズ変更（黄）の相互作用ゾーンが強調表示されています。

</td>
<td width="40%" style="border: 0;" valign="top">

![フレーム：対話ゾーン](frame.resources/graph-frames_interaction-zones.png "フレーム：対話ゾーン")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### スナップ

デフォルトでは、フレームを移動またはサイズ変更すると、中グリッドにスナップします。

<b>Ctrl</b> (Windows) / <b>Cmd</b> (macOS)キーを押したままにすると、このスナップが小さなグリッドに移動され、微調整が行われます。

</td>
<td width="40%" style="border: 0;" valign="top">

![フレーム:スナップグリッド](frame.resources/graph-frames_grid-snapping.gif "フレーム:スナップグリッド"){zoomable="yes"}

</td>
</tr>
</table>

## プロパティ

フレームを選択すると、[プロパティ](../../../../interface/properties/properties.md)ドックで次のプロパティを使用できます。

+++ タイトル

フレームの左上にある&#x200B;**タイトル**。 **タイトルの表示**&#x200B;プロパティを使用して、タイトルの表示のオンとオフを切り替えることができます。

タイトルのサイズを最小の画面サイズでロックして、グラフのズームアウト時にタイトルが読みやすくすることができます。 これを行うには、[グラフビュー](../../../../interface/the-graph-view/the-graph-view.md)ツールバーの&#x200B;**情報**&#x200B;ドロップダウンで「フレームタイトル」オプションをオンにします。

![フレーム:タイトル](frame.resources/graph_frames_title.gif "フレーム:タイトル"){zoomable="yes"}

+++

+++ 説明

**説明**&#x200B;は、フレームのコンテンツに注釈を付けるために使用できるオプションのテキストです。

HTMLタグを使用してテキストをフォーマットできます。 ![](frame.resources/graph-frames_html-markup-button.png) **HTMLマークアップ**&#x200B;ボタンをクリックすると、この書式が切り替わります。

詳しくは、以下の説明セクションを参照してください。

![フレーム：説明](frame.resources/graph-frames_description.gif "フレーム：説明"){zoomable="yes"}

+++

+++ カラー

**フレームの色**&#x200B;は、グラフビューのフレームを塗りつぶすために使用されます。 フレームが作成されると、既定では色が[ランダムに設定](#random-coloring)されます。

カラーピッカーを使用してカラーを編集します。 色のアルファチャンネルはフレームの&#x200B;*不透明度*&#x200B;を制御します。値0はフレームが完全に透明であることを示します。

![フレーム:カラー](frame.resources/graph-frames_colour.gif "フレーム:カラー"){zoomable="yes"}

+++

## 説明

フレームには、フレーム内に配置されるテキストで注釈を付けることができます。 テキストが左揃えで配置され、フレームの左上隅から開始します。 フレームの[Description](#properties)プロパティを使用してテキストを編集します。

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### 標準

<b>タイトル</b>は、フレームの左上に太字で表示されます。 タイトルの表示/非表示を切り替えることができます。

画面サイズを最小限に抑えることで、グラフをズームアウトしても読みやすいサイズに保つことができます。 これを行うには、[グラフビュー](../../../../interface/the-graph-view/the-graph-view.md)ツールバーの<b>情報</b>ドロップダウンで「フレームタイトル」オプションをオンにします。

</td>
<td width="40%" style="border: 0;" valign="top">

![フレーム （既定の説明）](frame.resources/graph-frames-descr.png "フレーム （既定の説明）"){zoomable="yes"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### HTMLの書式設定

フレームの&#x200B;**Description**&#x200B;プロパティのHTMLタグを使用して、テキストを書式設定できます。 同じプロパティの![](frame.resources/graph-frames_html-markup-button.png) **HTMLマークアップ**&#x200B;ボタンを使用して、書式設定を有効にする必要があります。

</td>
<td width="40%" style="border: 0;" valign="top">

![フレーム （HTML形式の説明）](frame.resources/graph-frames-descr-html.png "フレーム （HTML形式の説明）"){zoomable="yes"}

</td>
</tr>
</table>

このサンプルをフレームの「説明」プロパティにコピー&amp;ペーストして、この機能を自分でテストできます。

```
<h2>HTML formatting</h2>

<p>This is a description formatted using <b>HTML markup</b>.</p>

<p>Formattig text makes it more <i>pleasant</i>, <font color="#CC8822">impactful</font> and <code>clearly structured</code> for users.</p>

<p><img src="image_filepath">  Images are also supported! <sup>How nice!</sup></p>
```

テキストの書式設定に役立つタグのリストを次に示します。

+++ HTML書式タグ

|                          |                                             |
|--------------------------|---------------------------------------------|
| 太字 | `<b>...</b>` |
| 斜体 | `<i>...</i>` |
| カラー | `<font color="#4A567C">...</font>` |
| 段落 | `<p>...</p>` |
| 改行 | `<br>` |
| 見出し | `<h1>...</h1>`、`<h2>...</h2>`など |
| 画像 | `<img src="{path_to_image}">` |
| 上付文字 | `<sub>...</sub>` |
| 番号なしリスト（箇条書き） | `<ul>   <li>...</li>   <li>...</li>  </ul>` |
| 番号付きリスト（番号） | `<ol>   <li>...</li>   <li>...</li>  </ol>` |
| コード | `<code>...</code>` |


+++

## 包含ルール

オブジェクトが包含ルールを満たす場合、そのオブジェクトはフレームに含まれると見なされます。 これらの規則は、オブジェクトや特殊ケースによって異なります。 次に一覧を示します。

各イラストレーションの黄色の記号は、オブジェクトをフレームに含めるために、フレームの境界内に完全に収まる必要があるポイントまたは領域を表します。

+++ ノード

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

**中心点**&#x200B;が使用されています。

ノードの下に表示されるバッジ、コネクター、情報はすべて無視されます。

</td>
<td width="25%" style="border: 0;" valign="top">

![フレームの含み： nodes](frame.resources/frame_inclusion_node.png "フレームの含み： nodes")

</td>
</tr>
</table>

+++

+++ ドッキングされたノード

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

*host*&#x200B;ノードの&#x200B;**中心点**&#x200B;が使用されています。

ホストノードは、ノードがドッキングされているノードです。

複数のノードが1つのチェーンにドッキングされている場合、最後にドッキングされたノードのホストノードがチェーン全体に使用されます。

</td>
<td width="40%" style="border: 0;" valign="top">

![フレームの含み：ドッキングされているノード](frame.resources/frame_inclusion_node_docked.png "フレームの含み：ドッキングされているノード")

</td>
</tr>
</table>

+++

+++ 高いノード

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

ノードのHeightは、入力ノードまたは出力コネクターの数に応じて異なる場合があります。

コネクターの表示/非表示、追加/削除を切り替えると、ノードのHeightが&#x200B;*中心*&#x200B;から調整されます。

</td>
<td width="25%" style="border: 0;" valign="top">

![フレームの包含：トールノード](frame.resources/frame_inclusion_node_tall.png "フレームの包含：トールノード")

</td>
</tr>
</table>

+++

+++ ドットノード

ドットの&#x200B;**中心点**&#x200B;が使用されます。\
コネクター、ポータルアイコン、名前はすべて無視されます。

![フレームの含み：ドットノード](frame.resources/frame_inclusion_dot.png "フレームの含み：ドットノード")

+++

+++ コメント


<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

コメントの&#x200B;*バウンディングボックス* （黄色のアウトライン）の&#x200B;**中心点**&#x200B;が使用されます。

親になったコメントは、コメントの含めるルールに従いません。\
代わりに、*親*&#x200B;ノードの<b>中心点</b>が使用されます。

ノードの下に表示されるバッジ、コネクター、情報はすべて無視されます。

</td>
<td width="50%" style="border: 0;" valign="top">

![フレームの追加：コメント](frame.resources/frame_inclusion_comment.png "フレームの追加：コメント")

</td>
</tr>
</table>

![フレームの取り込み：親になったコメント](frame.resources/frame_inclusion_comment_parented.png "フレームの取り込み：親になったコメント"){width="256px"}

+++

+++ ピン

ピンアイコンの&#x200B;**ヒント**&#x200B;が使用されています。

![フレームの組み込み：ナビゲーションピン](frame.resources/frame_inclusion_pin.png "フレームの組み込み：ナビゲーションピン")

+++

+++ フレーム

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

入れ子になったフレームの&#x200B;**境界ボックス**&#x200B;が使用されています。

つまり、入れ子になったフレームを別のフレームの境界内に完全に含める必要があります。

タイトルは無視されます。

</td>
<td width="40%" style="border: 0;" valign="top">

![フレームの含み：ネストされたフレーム](frame.resources/frame_inclusion_frame.png "フレームの含み：ネストされたフレーム")

</td>
</tr>
</table>

+++

## サイズをコンテンツに合わせる

![フレーム:サイズをコンテンツに合わせる](frame.resources/graph-frames_fit-size-to-content.png "フレーム:サイズをコンテンツに合わせる")

グラフに調整を加えると、フレームがそのコンテンツに合わせて適切に調整されなくなる場合があります。 この場合、1つの中グリッドセルのパディングで、フレームの位置とサイズをコンテンツのスパンに合わせて自動調整することができます。

これを行うには、フレームのタイトルまたはヘッダーバーの&#x200B;**人民元** （[表示方法](#appearance)を参照）をクリックし、コンテキストメニューの<b>コンテンツにサイズを合わせる</b>をクリックします。

>[!NOTE]
>
> このオプションは、*1つ*&#x200B;以上のグラフオブジェクトがフレームの[包含ルール](../../../../interface/the-graph-view/graph-items/frame/frame.md)を満たしている場合に使用できます。

<table style="border: 0">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 説明テキストを調整する

フレームに説明がある場合は、可能であれば、説明の横の空白を使用するように調整されます。

含めるオブジェクトがそのスペースに収まらない場合、フレームのHeightは説明が収まるように調整されます。

</td>
<td style="border: 0;" valign="top">

![フレーム:コンテンツに合わせてサイズを調整（説明あり）](frame.resources/graph-frames_fit-description.png "フレーム:コンテンツに合わせてサイズを調整（説明あり）")

</td>
</tr>
</table>

+++ 例

![フレーム:サイズをコンテンツに合わせる(GIF)](frame.resources/graph-frames_fit-size-to-content.gif "フレーム:サイズをコンテンツに合わせる(GIF)"){width="80%" align="left" zoomable="yes"}

+++

## 自動拡張

![フレーム：自動拡張](frame.resources/graph-frames_auto-expand.png "フレーム：自動拡張")

グラフが大きくなると、フレームのコンテンツの配置を変更する必要が生じることがあります。 ノードを移動して追加するスペースを確保したり、コンテンツを読みやすくするためにより多くの間隔を空ける必要がある場合があります。

これらの調整を容易にするために、[選択したオブジェクト](#inclusion-rules)を動かす際に、フレームを自動で広げることが可能です。<b>Shift</b>を押しながらオブジェクトを動かすと、フレームの境界線がオブジェクトの境界内に収まるように自動で調整されます。

これは、複数のオブジェクトを含む選択範囲にも適用されます。 その場合、各オブジェクトのホストフレームは同時に調整されます。

オブジェクトがフレームの境界で完全に囲まれていなくても、オブジェクトの[包含の規則](#inclusion-rules)を満たす場合、フレームは、<b>Shift</b>キーが押されるとすぐに、そのオブジェクトを中グリッドのセルのパディングで完全に囲むように調整されます。

>[!NOTE]
>
> フレームの自動調整をトリガーまたはキャンセルするには、移動中に任意の時点で<b>Shift</b>キーを押したり離したりできますが、調整を効果的に適用するには、移動の完了時に&#x200B;*Shift*&#x200B;を押す必要があります。

+++ 例

![フレーム：自動拡張(GIF)](frame.resources/graph-frames_auto-expand.gif "フレーム：自動拡張(GIF)"){width="80%" align="left" zoomable="yes"}

+++

## フレームとコンテンツを個別に操作

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

フレームを動かす前に`Alt` (Windows、Linux) / `⌥` (macOS)を押したままにして、コンテンツとは別に動かします。
フレームのコンテンツは、フレームの移動中も同じ場所に表示されます。

</td>
<td width="40%" style="border: 0;" valign="top">

![フレーム: フレームのみ移動](frame.resources/graph-frames-move-frame-only.gif "フレーム: フレームのみ移動"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

選択範囲を描画する前に`Alt` (Windows、Linux) / `⌥` (macOS)を押したままにすると、選択範囲のフレームが無視されます。\
フレームのコンテンツのみが選択範囲に追加されます。

</td>
<td width="40%" style="border: 0;" valign="top">

![フレーム:コンテンツのみを選択します](frame.resources/graph-frames-marquee-select-content-only.gif "フレーム:コンテンツのみを選択します"){zoomable="yes"}

</td>
</tr>
</table>
