---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/gradient-dynamic.html"
breadcrumb-title: ""
description: 「グラデーション（動的）」ノードを使用して、入力パラメーターと値で制御できる動的なグラデーションを作成します。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Gradient (Dynamic)
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: グラデーション (ダイナミック)
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '313'
ht-degree: 8%
---

# グラデーション (ダイナミック)

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![アトミックノード:グラデーション動的](../atomic-nodes.resources/comp_dyngradient.png "アトミックノード:グラデーション動的"){width="200px"}

<b>イン：</b> アトミックノード

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

別の画像のピクセルの行または列によって提供されたグラデーションを使用して、画像内のグレースケール値を再マップします。

これはグラデーションノードに代わるわずかな機能ですが、グラデーションノードとは異なり、グラデーションカラーキーは内部では定義されず、外部入力から取得されます。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="gradient-dynamic.resources/gradient-dynamic-tooltip.gif" alt="gradient-dynamic tooltip" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

これは主に、カラーパラメーターがノードの外部に表示されるため、パラメーターを移動できない問題を回避することができます。 これが「ダイナミック」な機能です。

Gradient (Dynamic)は単独で使用するのが難しいノードではありませんが、使用する方がやや高度です。ほとんどの標準の使用は、通常のGradientノードでカバーできます。

このノードは、グラデーションエディタのキーシステムによって制限しすぎて、カラーとランプの位置をグラフの他の入力、パラメータ、および部分によって制御したい場合に使用します。

また、グラデーション入力位置スライダーを使用して、単一のランプ入力内に保存された複数のグラデーションを交互に切り替えることもできます。



## パラメーター

|  |  |
| --- | --- |
| <b>グラデーションのアドレス指定</b> *ブーリアン* | グラデーションを繰り返す（タイル状にする）か、クランプするかを設定します。   このパラメーターは、グレースケール入力の[0, 1]の範囲のHDRピクセルのうち、[0, 1]までのクランプまたは折りたたみを処理する方法を指定します。 |
| <b>グラデーションの向き</b> *整数* | 「グラデーション入力」をサンプリングする軸を設定します。<ul data-preserve-html="true"> <li data-preserve-html="true"><i>水平方向：</i> X軸のピクセル列をサンプリングします。</li> <li data-preserve-html="true"><i>垂直方向：</i> Y軸のピクセル列をサンプリングします。</li> </ul> |
| <b>グラデーションの入力位置</b> *浮動小数* | 「グラデーション入力」でサンプリングされるピクセルの行または列の正規化された位置。 |

## 入力コネクター

|  |  |
| --- | --- |
| <b>グレースケール入力</b> *グレースケール*&#x200B;プライマリ | 再マップするグレースケールイメージ。 |
| <b>グラデーション入力</b> *カラー/グレースケール* | グラデーションはこの画像からサンプリングされます |


## 例

*近日公開。*
