---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/interface/the-graph-view/node-alignment-tools.html"
breadcrumb-title: ""
description: よりクリーンで読みやすいグラフを作成するには、ノードアラインメントツールを使用して、グラフビュー内のノードを整理し、位置合わせします。
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Node alignment tools
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: ノード整列ツール
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '519'
ht-degree: 1%
---

# ノード整列ツール

![ノードアラインメントツールバー](node-alignment-tools.resources/node-alignment-toolbar.png "ノードアラインメントツールバー"){zoomable="yes"}

ノードアラインメントツールを使用すると、ノードをグラフに配置して、読みやすさとオーサリングの操作性を向上させることができます。 ノードを整列し、均等に分散してグリッドにスナップするためのアクションを提供します。

これらは、現在選択されている<b>ノードにのみ</b>作用します。

>[!NOTE]
>
> キーボードショートカット
> 
> 一部のアクションには、クイックアクセス用のキーボードショートカット(H、V、S)があります。以下のアクションのリストでは、括弧の間に表示されています。
> 
> これらは、ノードに割り当てられた[キーボードショートカット](../../../interface/preferences-window/preferences-window.md)を上書きすることに注意してください。

## アラインメント

節点は、水平および垂直に位置合わせできます。各軸には、次の3つのモードがあります。

### 水平方向のアラインメント

<b>![](node-alignment-tools.resources/node-alignment-h-left.png)左：</b>選択したノードの左側を左端のノードの左側に揃えます。

<b>![](node-alignment-tools.resources/node-alignment-h-center.png)中心(H):</b>選択したノードの水平方向の中心を、ノードを囲むバウンディングボックスの水平方向の中心に合わせます。

<b>![](node-alignment-tools.resources/node-alignment-h-right.png)右：</b>選択したノードの右側を右端のノードの右側に揃えます。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![ノードアラインメントツール：左](node-alignment-tools.resources/node-alignment-left.gif "ノードアラインメントツール：左"){zoomable="yes"}\
*残り*

</td>
<td style="border: 0;" valign="top">

![ノードアラインメントツール：センター](node-alignment-tools.resources/node-alignment-center.gif "ノードアラインメントツール：センター"){zoomable="yes"}\
*中心*

</td>
<td style="border: 0;" valign="top">

![ノードアラインメントツール：右](node-alignment-tools.resources/node-alignment-right.gif "ノードアラインメントツール：右"){zoomable="yes"}\
*右*

</td>
</tr>
</table>

### 垂直方向のアラインメント

<b>![](node-alignment-tools.resources/node-alignment-v-top.png)上：</b>選択したノードの上の面を一番上のノードの上の面に合わせます。

<b>![](node-alignment-tools.resources/node-alignment-v-middle.png)中央(V):</b>選択したノードの垂直方向の中心を、ノードを囲むバウンディングボックスの垂直方向の中心に合わせます。

<b>![](node-alignment-tools.resources/node-alignment-v-bottom.png)下：</b>選択したノードの下の辺を一番下のノードの下の辺に揃えます。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![ノードアラインメントツール： top](node-alignment-tools.resources/node-alignment-top.gif "ノードアラインメントツール： top"){zoomable="yes"}\
*上位*

</td>
<td style="border: 0;" valign="top">

![ノードアラインメントツール：中央](node-alignment-tools.resources/node-alignment-middle.gif "ノードアラインメントツール：中央"){zoomable="yes"}\
*中央*

</td>
<td style="border: 0;" valign="top">

![ノードアラインメントツール： bottom](node-alignment-tools.resources/node-alignment-bottom.gif "ノードアラインメントツール： bottom"){zoomable="yes"}\
*下*

</td>
</tr>
</table>

### スタック

<b>スタック </b>オプション![](node-alignment-tools.resources/node-alignment-stack.png)を使用すると、アラインメントを使用する際に<b>重なりを避ける</b>ことができます。 デフォルトでは有効になっています。

有効にすると、ノードは選択範囲内の別のノードと衝突するまで、参照位置に可能な限り移動します。 これにより、各ノードの間に1つの中間グリッドセルのマージンを持つ選択した軸内で効率的にスタックされます。

![ノードアラインメントツール：スタッキング](node-alignment-tools.resources/node-alignment-stacking.gif "ノードアラインメントツール：スタッキング"){width="80%" zoomable="yes"}

## 配布

目的の軸上の現在の選択範囲の各頂点にある節点の間に節点を均等に配置できます。

<b>![](node-alignment-tools.resources/node-alignment-distribute-h.png)水平方向：</b>選択範囲の左端のノードと右端のノードの間に均等に配置されます。

<b>![](node-alignment-tools.resources/node-alignment-distribute-v.png)縦方向：</b>選択したノードの最上位ノードと最下位ノードの間にノードが均等に配置されます。

ディストリビューションの目的は、ノードのサイズに関係なく、ノード間の<b>均等間隔</b>です。

複数のノードの中心が選択した軸に完全に揃っている場合、それらのノードは残り、ディストリビューションでは<b>1として扱われます</b>。 調整されたノードの&#x200B;*最大*&#x200B;は、偶数間隔の計算に使用されます。

選択した軸の合計サイズが選択したノードで使用可能なスペースより大きい場合、オーバーラップが発生する可能性があることに注意してください。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

![ノードアラインメントツール：水平分布](node-alignment-tools.resources/node-distribution-h.gif "ノードアラインメントツール：水平分布"){zoomable="yes"}\
*水平方向*

</td>
<td width="50%" style="border: 0;" valign="top">

![ノードアラインメントツール：垂直分布](node-alignment-tools.resources/node-distribution-v.gif "ノードアラインメントツール：垂直分布"){zoomable="yes"}\
*垂直方向*

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## スナップ

<b>スナップ(S) ![](node-alignment-tools.resources/node-alignment-snap.png)</b>操作は、選択した各ノードを移動させて、左上隅が中間グリッド上の最も近い点に配置されるようにします。

</td>
<td width="40%" style="border: 0;" valign="top">

![ノードアラインメントツール： グリッドスナップ](node-alignment-tools.resources/node-alignment-snapping.gif "ノードアラインメントツール： グリッドスナップ"){zoomable="yes"}

</td>
</tr>
</table>
