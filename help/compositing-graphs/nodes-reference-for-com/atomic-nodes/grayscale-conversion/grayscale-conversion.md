---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/grayscale-conversion.html"
breadcrumb-title: ""
description: グレースケール変換ノードを使用して、様々な変換方法でカラーテクスチャをグレースケールに変換します。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Grayscale conversion
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: グレースケール変換
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '278'
ht-degree: 7%
---

# グレースケール変換

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![アトミックノード:グレースケール変換](../atomic-nodes.resources/comp_grayscaleconversion.png "アトミックノード:グレースケール変換"){width="200px"}

<b>イン：</b> アトミックノード

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

各カラーチャンネルの輝度に重み付けを行い、カラー画像をグレースケールに変換します。

このノードは、目的のチャンネル（1に設定する必要がある）を除くすべての「チャンネルの重み」を0に設定することにより、カラー画像からグレースケールチャンネルを抽出するための最適化方法として使用できます。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="grayscale-conversion.resources/grayscale-conversion-tooltip.gif" alt="グレースケール変換ツールチップ" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

ほとんどのノードは、グレースケールまたはカラーで出力するように設定できます。グレースケールまたはカラーは、簡単でパフォーマンス上の理由から好まれます。

実際、最初からグレースケールで作業し、ワークフローの後半で、例えば[グラデーションマップ](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/gradient-map/gradient-map.md)ノードを使用して、画像をカラー化することをお勧めします。

つまり、グレースケール変換ノードは通常、カラー画像をグレースケールに変換する場合にのみ使用されます。 その場合は、[グレースケール変換の詳細設定](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/grayscale-conversion-adv/grayscale-conversion-advanced.md)と[マスクの色](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/color-to-mask/color-to-mask.md)も参照してください。



## パラメーター

|  |  |
| --- | --- |
| <b>チャンネルの太さ</b> *浮動小数4* | グレースケール変換の各RGBAチャンネルのウェイトを設定します。   デフォルトでは、RGBチャンネルで均等に分割されます。 |
| <b>アルファを統合</b> *ブーリアン* | グレースケール値にはAlpha情報を含めることができないため、最終的なグレースケール結果に対するAlphaの動作を設定します。   *True*&#x200B;の場合、グレースケール変換は入力画像のアルファチャンネルに対して乗算されます |
| <b>背景の値</b> *浮動小数* | 入力にアルファマスクが含まれている場合に、ベース背景値を設定します。 つまり、透明として扱うピクセルを指定します。   *&#39;アルファの平坦化&#39;が&#39;True&#39;に設定されている場合に使用できます。* |

## 入力コネクター

|  |  |
| --- | --- |
| <b>入力</b> *色*&#x200B;プライマリ | 処理するカラー画像。 |


## 例

*近日公開。*
