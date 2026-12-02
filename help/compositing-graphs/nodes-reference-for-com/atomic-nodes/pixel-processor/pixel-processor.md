---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/pixel-processor.html"
breadcrumb-title: ""
description: ピクセルプロセッサーノードを使用すると、高度なテクスチャ処理用のカスタム式を使用して個々のピクセルを処理できます。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Pixel processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: ピクセルプロセッサー
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '359'
ht-degree: 1%
---

# ピクセルプロセッサー

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![アトミックノード: ピクセルプロセッサー](../atomic-nodes.resources/comp_pixelprocessor.png "アトミックノード: ピクセルプロセッサー"){width="200px"}

<b>イン：</b> アトミックノード

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

指定した[Substance関数グラフ](../../../../function-graphs/the-function-graph/the-function-graph.md)の結果を各ピクセルの値とするイメージを生成します。

このピクセルプロセッサーを使用すると、オプションの入力で、出力として返される各ピクセルに対してカスタム関数を実行できます。

このノードは、数学演算を実行してグラフ内の結果を返すことができるため、これまでで最も汎用性の高いノードです。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="pixel-processor.resources/pixel-processor-tooltip.gif" alt="ピクセルプロセッサツールチップ" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

[FX-Map](../../../../function-graphs/fxmaps/fxmaps.md)と同様に、操作を実行するには内部機能を設定する必要があります。 ピクセルプロセッサーがFX-Mapと異なる点は、パターンの配置には重点を置かず、パターンの形状と配置を制御する複数の機能がある点です。 代わりに、各ピクセルに対して並列に1つの関数が実行され、各ピクセルは隣接するピクセルの計算結果を認識しません。

このピクセルプロセッサーは、[バリュープロセッサー](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md)に似ています。これは1つの値でのみ実行され、ピクセルプロセッサーと比較して適切な最適化を行うことができます。

ノードベースのエディターで[シェーダー](../../../../learning-tutorials/essentials/glossary/glossary.md#s)関数を作成する場合は、ピクセルプロセッサーを使用すると使い慣れた環境を実現できます。

>[!TIP]
>
> ピクセルプロセッサーと[Substance関数グラフ](../../../../function-graphs/the-function-graph/the-function-graph.md)の使用を開始するには、以下の[サンプルプロジェクト](#sample-projects)のセクションを参照してください。
> この種のグラフを扱い、数学的な演算を行うことは、このノードから何かを得るために必須です。
>
> [バリュープロセッサー](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md)ノードは、次のことを学ぶための良い出発点でもあります。
> 
> また、[UV](../../../../learning-tutorials/essentials/glossary/glossary.md#u)、[テクスチャサンプリング](../../../../learning-tutorials/essentials/glossary/glossary.md#t)、およびベクターの概念を理解しておくことをお勧めします。


## パラメーター

|  |  |
| --- | --- |
| <b>カラーモード</b> *ブーリアン* | グレースケールとカラー出力画像を切り替えます。 |
| <b>ピクセル関数あたり</b> *浮動小数/浮動小数4* | [Substance関数のグラフ](../../../../function-graphs/the-function-graph/the-function-graph.md)が出力イメージのピクセルごとに評価されました。   現在のピクセルの[正規化](../../../../learning-tutorials/essentials/glossary/glossary.md#n)位置にアクセスするには、<b>$pos</b>変数に設定された[Get 浮動小数 2](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md)ノードを使用します。 |

## 入力コネクター

|  |  |
| --- | --- |
| <b>入力画像 #</b> *グレースケール/カラー* | [Sample color](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md)または[Sample grayscale](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md)ノードを使用して、指定されたインデックスの入力の値にアクセスします。 |


## 例

*近日公開。*


## サンプルプロジェクト

<table style="border: 0">
{{sample-pixel-processor}}
{{sample-pixel-processor-convolution}}
{{sample-pixel-processor-loop}}
{{sample-functions-in-sbs-graphs}}
</table>
