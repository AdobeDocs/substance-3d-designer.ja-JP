---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/sampler-nodes.html"
breadcrumb-title: ""
description: Substance 3D Designer関数グラフのサンプラーノードにアクセスして、テクスチャをサンプルし、カラー値を抽出します。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Samplers
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: サンプラ
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '386'
ht-degree: 1%
---

# Samplerノード

これらのノードは、指定された2D座標で入力画像の値をサンプリングします。

**サンプルグレイ**&#x200B;は、グレースケールイメージの入力&#x200B;**Position**&#x200B;で輝度値をサンプリングし、**浮動小数**&#x200B;値として出力します。

**サンプルカラー**&#x200B;は、カラー画像の入力&#x200B;**Position**&#x200B;でRGBA値をサンプリングし、R、G、B、AコンポーネントがそれぞれX、Y、Z、Wコンポーネントにマップされた&#x200B;**浮動小数4**&#x200B;値として出力します。

![Samplerノード](sampler-nodes.resources/image2016-1-12-14-45-43.png "Samplerノード"){width="80%" zoomable="yes" align="center"}

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

座標は入力の左上隅から始まり、水平および垂直に0 ～ 1の範囲です。

この範囲外の位置は、選択した&#x200B;**アドレス指定モード**&#x200B;に従って処理されます（以下を参照）。

</td>
<td width="30%" style="border: 0;" valign="top">

![ピクセル座標](sampler-nodes.resources/samplercoords.png "ピクセル座標")

</td>
</tr>
</table>

>[!NOTE]
>
> **Position**&#x200B;入力は、画像のX座標とY座標が値のX要素とY要素にそれぞれマップされる浮動小数 2値である必要があります

## パラメーター

+++ 入力画像

サンプリングに使用するノード入力を選択できます。

リストは、現在接続されている入力に動的に適応します。 つまり、ノード入力を接続する際にエントリが追加されます。

入力の番号は0から始まるため、ノードの最初の入力に接続されたイメージは&#x200B;*入力画像 0*&#x200B;として表示されます。

+++

+++ フィルタリングモード

解像度の違いによりサンプル画像のピクセルが出力画像に正確にマッピングされない場合の補間方法を定義できます。

**最も近い**\
ピクセルは、一致する座標でターゲット&#x200B;*をそのまま*&#x200B;にマップされます。 ターゲットの解像度が低い場合は、ピクセルが完全に無視されることがあります。 ターゲットの解像度が高い場合は、スパンをカバーするすべてのピクセルにマップされます。 出力は&#x200B;*鮮明*&#x200B;で、わずかに&#x200B;*エイリアスが発生*&#x200B;しているように見えます。

**フィルタリング**\
フィルタリング処理は、元の画像に適用されます。元の画像のピクセルが対象の解像度にマッピングされ、ピクセル間のトランジションが&#x200B;*滑らかになります*。 出力は&#x200B;*より滑らか*&#x200B;で、わずかに&#x200B;*ぼやけて*&#x200B;見えます。

+++

+++ アドレス指定モード

`[0;1]`範囲外の位置の値を処理する方法を制御します。

**繰り返し**\
値の増加に応じて`[0;1]`の範囲をループします。\
例： 3.4は0.4、-1.7は0.3です。

**エッジにクランプ**\
`[0;1]`の範囲外の値を最も近い制限値にクランプします。\
例： .3.4は1、-1.7は0です。

+++
