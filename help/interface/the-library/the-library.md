---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/interface/the-library.html"
breadcrumb-title: ""
description: Substance 3D Designerのライブラリを使用して、ノードプリセット、マテリアル、カスタムコンテンツにアクセスして管理します。
helpx_creative_field: ""
helpx_description: Designer > Interface > Library
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: ライブラリ
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 0%
---

# ライブラリ

Substance 3D Designerの&#x200B;**ライブラリ**&#x200B;パネルとそのレイアウト、およびコンテンツの検索やフィルタリングに使用できるツールを紹介します。

![ライブラリ](the-library.resources/library-main.png "ライブラリ"){width="80%" zoomable="yes" align="center"}

## 概要

**ライブラリ**&#x200B;パネルは、グラフで作業する必要のあるすべての&#x200B;*アセット*&#x200B;を見つけて集めることができる、分割ビュー&#x200B;*リソースマネージャー*&#x200B;です。

ハードドライブ上またはネットワーク上の&#x200B;*フォルダー*&#x200B;が監視され、[プロジェクト設定](../../interface/preferences-window/project-settings/project-settings.md)の[ライブラリ監視パス](https://docs.substance3d.com/display/SDDOC/Project+Settings#ProjectSettings-proj-libraryLibrary)の一覧に追加されます。 これらのフォルダーで行われたすべての変更（コンテンツの追加、削除、更新）は、*ライブラリ&#x200B;**に*引き継がれます。**

>[!WARNING]
>
> **カスタムコンテンツについて**
> 
> カスタムリソースは&#x200B;**Library**&#x200B;に追加されますが、既存の分類項目に対して設定されたフィルタリング規則のため、表示されない可能性があります。 プロジェクトの作業中にコンテンツが確実に見つかるように、フォルダーに整理された独自のフィルターを作成することをお勧めします。\
> 詳細については、ドキュメントの[カスタムコンテンツとフィルターの管理](./managing-custom-content/managing-custom-content-and-filters.md)セクションを参照してください。

**ライブラリ**&#x200B;は、サポートされているすべてのアセットを監視できます[リソース](../../resources/resources.md):

* [Substanceパッケージ](../../before-you-start/overview/overview.md) (SBS)および[Substanceアーカイブ](../../before-you-start/overview/overview.md) (SBSAR)からのグラフ
* [ビットマップ画像](../../resources/bitmap-resource/bitmap-resource.md)
* [ベクター画像](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)
* [関数グラフ](../../function-graphs/function-graphs.md)
* [AxF ファイル](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)
* [フォント](../../resources/font-resource/font-resource.md)
* [3D シーン](../../resources/3d-scene-resource/3d-scene-resource.md)

パネルは2つの主要な部分に分かれています。

* 左側の「**カテゴリ**」セクション
* 右側の&#x200B;**コンテンツ**&#x200B;セクション

## カテゴリ

**ライブラリ**&#x200B;パネルの左側にある&#x200B;**カテゴリ**&#x200B;セクションには、すべてのアセット&#x200B;*カテゴリ* （フォルダー）と&#x200B;*フィルター*&#x200B;がツリービューとして含まれています。\
このツリービューの任意の項目をクリックすると、その項目の内容と&#x200B;*すべての子項目*&#x200B;の内容を表示できます。

### カテゴリ

デフォルトのカテゴリとフィルターには、Designerに付属しているすべてのアセットが含まれています。 これらは編集または削除できません。\
デフォルトのカテゴリは次のとおりです。

* お気に入り：「お気に入り」としてフラグを設定したすべてのアセットを収集します
* [グラフ項目](../../interface/the-graph-view/graph-items/graph-items.md): グラフを整理するための特別なオブジェクトを一覧表示します
* [アトミックノード](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md): [Substance グラフ](../../compositing-graphs/substance-compositing-graphs.md)のアトミックノードを一覧表示します
* [FX-Mapのノード](../../function-graphs/fxmaps/fxmaps.md): [FX-Map](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)のノードによって計算されたグラフに固有のノードが含まれます
* [関数ノード](../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/atomic-function-nodes.md): [関数グラフ](../../function-graphs/function-graphs.md)のアトミックノードを一覧表示します
* [テクスチャジェネレーター](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/texture-generators.md):コンテンツを自律的に生成する[Substance グラフ](../../compositing-graphs/substance-compositing-graphs.md)を表すノードが含まれています
* [フィルター](../../compositing-graphs/nodes-reference-for-com/node-library/filters/filters.md)：入力を変更する[グラフ](../../compositing-graphs/substance-compositing-graphs.md)を表すノードが含まれています
* [スプラインとパスツール](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-paths-tools.md): [スプライン](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/spline-tools/spline-tools.md)および[パス](../../compositing-graphs/nodes-reference-for-com/node-library/spline-paths-tools/path-tools/path-tools.md)ノードのカタログ
* [SDF 関数](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md#sdf-functions): [シェイプスプラッタv2](../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md)および[3Dビューア](../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/3d-viewer/3d-viewer.md)ノードと共に使用する3D SDF 関数を作成するためのノードが含まれます
* [関数](../../function-graphs/nodes-reference-for-fun/function-node-library/function-node-library.md): [関数グラフ](../../function-graphs/the-function-graph/the-function-graph.md)を表すノードが含まれます
* [3Dビュー](../3d-view/3d-view.md): 3D シーン内の画像ベースの照明に使用されるマップに関連するコンテンツを提供します – [3D ビュー](../../interface/3d-view/3d-view.md)など – オーサリング環境マップ用の環境マップやノードなど
* PBR マテリアル：他のノード、「レシピ」、またはカスタムワークスペースの設定をテストするためのプレースホルダーとして使用できる、事前に作成されたマテリアル。 オーサリングマテリアルについて学ぶには、専用の[マテリアルサンプル](../../compositing-graphs/creating-compositing-gra/material-samples/material-samples.md)を参照することをお勧めします。
* [値](../../compositing-graphs/nodes-reference-for-com/node-library/values/constant.md): グラフで単純な値を生成するためのノードです。

## コンテンツ

**ライブラリ**&#x200B;のコンテンツは、*ラベル付きサムネール*&#x200B;として表示されます。 これらのサムネールは、次の要因に応じて異なる側面を持ちます。

* [SBS](../../before-you-start/overview/overview.md)および[SBSAR](../../before-you-start/overview/overview.md)ファイルの[Substance グラフ](../../compositing-graphs/substance-compositing-graphs.md)は、*最初の出力*&#x200B;で表されます。グラフの作成者によって設定された場合は、*カスタムアイコン*&#x200B;で表されます
* [ビットマップ](../../resources/bitmap-resource/bitmap-resource.md)と[ベクターグラフィック (SVG)](../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)は、ビットマップ自体の&#x200B;*ミニチュアレンダリング*&#x200B;で表されます
* [3D シーン](../../resources/3d-scene-resource/3d-scene-resource.md)、[関数グラフ](../../function-graphs/the-function-graph/the-function-graph.md)、[フォント](../../resources/font-resource/font-resource.md)および[AxF](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)ファイルは、各種類の&#x200B;*汎用アイコン*&#x200B;で表されます

>[!WARNING]
>
> **サムネールに問題がある場合**
> 
> ライブラリサムネールに関連する問題（間違った画像、更新アイコンでレンダリングが止まるなど）のトラブルシューティングに推奨される手順 は、*サムネールの更新*&#x200B;を手動でトリガーします。\
> これを行うには、[環境設定ウィンドウ](../../interface/preferences-window/preferences-window.md)の[ライブラリ](../../interface/preferences-window/preferences-window.md)セクションにある&#x200B;**サムネイルの再構築**&#x200B;ボタンを使用します。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### ライブラリのアセットの使用

ライブラリのアセットを使用するには、目的の場所に&#x200B;*ドラッグ&amp;ドロップ*&#x200B;します。\
**Ctrl**&#x200B;キーを押しながらアイテムをクリックすると、**コンテンツ**&#x200B;セクションで&#x200B;*複数*&#x200B;個のアイテムを選択できます。 この場合、ドラッグアンドドロップ操作によって、*選択範囲全体*&#x200B;のグラフにノードが配置されます。

</td>
<td width="50%" style="border: 0;" valign="top">

![ライブラリからノードを削除しています](the-library.resources/library-create-node.gif "ライブラリからノードを削除しています"){zoomable="yes"}

</td>
</tr>
</table>

### 名前によるアセットの検索

**コンテンツ**&#x200B;セクションの左上にある&#x200B;**検索**&#x200B;バーを使用すると、*任意のアセットを名前*&#x200B;で検索できます。 この方法でコンテンツを検索する場合、**カテゴリ**&#x200B;セクションの現在の選択範囲は無視され、**ライブラリ**&#x200B;の&#x200B;*コンテンツ全体*&#x200B;が検索されます。\
**検索**&#x200B;バーの横にある![](the-library.resources/library-icon-search-filter.png) **フィルターの条件…**&#x200B;アイコンを使用して、検索結果を&#x200B;*グラフの種類*&#x200B;でフィルターできます。

>[!NOTE]
>
> 検索バーでは、探しているアセットの名前だけでなく、アセットに含めることができる&#x200B;*タグ*&#x200B;またはアセットが属する&#x200B;*カテゴリ*&#x200B;も考慮されます。\
> 例えば、「*通常*」と入力すると、法線マップの作成または編集に使用できるすべてのアセットが表示されます。 これは、新しいノードを発見するための良い方法であり、したがって、新しい可能性があります！

![ライブラリでのアセット検索](the-library.resources/library-search-2.png "ライブラリでのアセット検索"){width="80%" zoomable="yes" align="center"}

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

### ライブラリアセットの表示

![](the-library.resources/library-icon-view-mode.png) **表示モード**&#x200B;ドロップダウンボタンを使用して、コンテンツ項目の表示サイズを選択できます。

</td>
<td width="25%" style="border: 0;" valign="top">

![ライブラリアセット表示モード](the-library.resources/library-display-modes.png "ライブラリアセット表示モード")

</td>
</tr>
</table>

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

![](the-library.resources/library-icon-toggle-label.png) **ラベルの切り替え**&#x200B;ボタンを使用すると、ノードのラベルを表示または非表示にできます。

</td>
<td width="50%" style="border: 0;" valign="top">

![ラベルの切り替え](the-library.resources/library-toggle-label.png "ラベルの切り替え"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

コンテンツ項目にカーソルを置くと、項目の&#x200B;*説明*&#x200B;が作成者によって指定されている場合は、短時間の後にツールチップが表示されます。\
*アイテムの右クリック*&#x200B;すると、そのアイテムのソースファイルへのパスなどの追加情報が表示されます。

</td>
<td width="40%" style="border: 0;" valign="top">

![アセット情報のツールヒント](the-library.resources/library-item-tooltip.png "アセット情報のツールヒント"){zoomable="yes"}

</td>
</tr>
</table>

>[!NOTE]
>
> [インスタンス化](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md) （アトミックノード以外）の場合、このパスは、システムのファイルブラウザーにファイルを表示する&#x200B;*ハイパーリンク*&#x200B;です。\
> アトミックノードは特殊なエイリアスのパスを使用します（例： `graphatomic://`、`structure://`、...） このライブラリは、内部ライブラリを指しているためクリックできません。

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### お気に入り

![](the-library.resources/library-icon-favoritepng.png) **[お気に入りに追加]**&#x200B;ボタンを使用すると、<b>コンテンツ</b>セクションの任意のアイテムを&#x200B;**お気に入り**&#x200B;リストに追加できます。 このボタンを使用すると、このリストにコンテンツが既に追加されている場合は、*削除*&#x200B;することもできます。

この一覧にコンテンツが追加されると、そのコンテンツは&#x200B;**Library**&#x200B;の&#x200B;**お気に入り**&#x200B;カテゴリで利用可能になり、グラフ内のノードを検索する際に&#x200B;**Node**&#x200B;メニューリストの&#x200B;*top*&#x200B;に表示されます（検索語が一致する場合）。

</td>
<td width="30%" style="border: 0;" valign="top">

![ライブラリのお気に入り](the-library.resources/library-favourites.png "ライブラリのお気に入り"){zoomable="yes"}

</td>
</tr>
</table>
