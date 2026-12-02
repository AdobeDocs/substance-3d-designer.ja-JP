---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/warp.html"
breadcrumb-title: ""
description: ワープノードを使用して、ゆがみエフェクトをテクスチャに適用し、ワープやディスプレイスメントエフェクトを作成します。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Warp
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: ワープ
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '260'
ht-degree: 9%
---

# ワープ

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![アトミックノード:ワープ](../atomic-nodes.resources/comp_warp.png "アトミックノード:ワープ"){width="200px"}

<b>イン：</b> アトミックノード

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

別のグラデーション入力から計算されたスロープに従って入力画像のピクセル値を移動し、結果として変形を行います。

指向性ワープとは異なり、この節点は、グラデーション入力の勾配またはグラデーションによって定義される方向に、白い領域から均一に押し出されます。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="warp.resources/warp-tooltip.gif" alt="ワープツールヒント" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

このノードは、エフェクトの結果がグラデーション入力に大きく依存するため、少し扱いにくいことがあります。グラデーションをわずかに微調整すると、同じ強度値で視覚的に大きな違いが生じる可能性があります。 グラデーション入力のコントラスト、輝度、スケール、およびこのノードの適用度スライダーを調整します。

ノードを理解している場合、この法線マップの動作は、グラデーション入力を[法線マップ](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/normal/normal.md)に変換し、法線マップベクトルで定義される方向にベース入力を変形させることと似ていると考えられます。 実際、[ベクターワープ](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/vector-warp/vector-warp.md)でも同じことが可能です。 同様の効果は、[ぼかし(勾配)](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blurs/slope-blur/slope-blur.md)でも見つけることができます。



## パラメーター

|  |  |
| --- | --- |
| <b>適用度</b> *浮動小数* | ワープの強さを設定します。 |
| <b>入力フィルターリングモード</b> *ブーリアン* | 入力のサンプリングに最も近いフィルタリングを使用するか、バイリニアデータを使用するかを指定します。 |

## 入力コネクター

|  |  |
| --- | --- |
| <b>入力</b> *グレースケール/カラー*&#x200B;プライマリ | カラーまたはグレースケールイメージ。 |
| <b>グラデーション入力</b> *グレースケール* | グレースケール入力画像のグラデーションの勾配によって、出力画像のワープエフェクトが決まります。 |


## 例

*近日公開。*
