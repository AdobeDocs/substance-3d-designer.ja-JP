---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/curve.html"
breadcrumb-title: ""
description: '[カーブ]ノードを使用すると、カスタマイズ可能なカーブを使用してテクスチャ値を調整し、正確なカラーと明るさのコントロールを行うことができます。'
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Curve
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: カーブ
user-guide-description: ""
user-guide-title: ""
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '608'
ht-degree: 2%
---

# カーブ

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![アトミックノード:カーブ](../atomic-nodes.resources/comp_curve.png "アトミックノード:カーブ"){width="200px"}

<b>イン：</b> アトミックノード

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

カスタムカーブを使用して、画像内の値を再マップします。

このノードは、他の2D画像編集アプリケーションと同様に、画像の色調の再マッピングのためのインターフェイスを提供します。 ユーザーはポイントを配置し、ベジェ曲線を調整して入力を再マップできます。このマップには、グレースケールとカラーがあります。この機能は、グラデーション効果と組み合わせて使用すると、特定のHeightプロファイルに再マップできるので特に便利です。これにより、ベベルプロファイルなどの非常に正確なモデリングが可能になります。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="curve.resources/curve-tooltip.gif" alt="曲線ツールチップ" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

他のほとんどのノードとは異なり、カーブノードには、スライダとパラメータを持つ標準的なインタフェースはありませんが、代わりに完全なカーブエディタが表示されます。 使用方法については、次の拡張可能なセクションを参照してください。

[ただし、これは、Curveノードのパラメーターをサブグラフに表示できないことを意味します](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)。 ここでの唯一のオプションは、[Multi-Switch](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md)を使用して、異なる曲線プロファイル間を切り替えることです。



## パラメーター

|  |  |
| --- | --- |
| <b>カーブの適用/表示</b> *ブーリアン* | ユーザーカーブを入力画像に適用する代わりに、出力にコピーできます |
| <b>曲線アドレス指定</b> *ブーリアン* | このパラメーターは、入力の[0, 1]範囲外のHDRピクセルの処理方法（[0, 1]までクランプまたは折りたたみ）を指定します。 |
| <b>曲線</b> *曲線キーの配列* | 入力グレースケール値のマッピングに使用するカスタムカーブ。   [曲線エディター](#curve-editor)を使用して編集できます。 |

## カーブエディタ

### ポイントの作成と移動

ポイントを作成するには、カーブビューの任意の場所をダブルクリックします。

![](curve.resources/createmovepoint.gif)

### ポイントの影響を制御する

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

正確な結果を得るために、曲線ノードには点ごとに異なるモードがあります。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/curvepointsmodes.gif){zoomable="yes"}

</td>
</tr>
</table>

![](curve.resources/reset.png){width="20px"}ポイントモードを既定値にリセットします。

![](curve.resources/lock.png){width="20px"} 2つのベジェハンドラーをロックまたはロック解除して、ユーザーがまとめて移動したり、個別に移動したりできるようにします。

![](curve.resources/bezier_both.png){width="20px"}ポイントの両側はベジェハンドラーによって制御されます。

![](curve.resources/bezier_r.png){width="20px"}ポイントの右側はベジェハンドラーによって制御され、左側は平らな状態のままです。

![](curve.resources/bezier_l.png){width="20px"}ポイントの左側はベジェハンドラーによって制御され、右側は平らな状態を維持します。

![](curve.resources/flat.png){width="20px"}点の側面は平らなままです

### 入力ヒストグラムを表示

![](curve.resources/histogram.png){width="20px"}をクリックすると、入力のヒストグラムの表示/非表示を切り替えることができます。

![](curve.resources/input_histogram.png)

### 各チャンネルを個別に制御する（カラー入力）

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

カラーノードを入力すると、各チャンネルのカーブを調整できます。

右上にあるドロップダウンリストで、調整する曲線を選択します。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/channels_curves.png){zoomable="yes"}

</td>
</tr>
</table>

RGBカーブモードでは、![](curve.resources/channels.png){width="20px"}をクリックして個々のチャンネルカーブを切り替えることができます。



### 位置合わせ、鏡像化、反転

カーブビューを右クリックすると、さらにオプションが表示されます。

* **上に揃える：**&#x200B;選択したポイントを水平方向に最も高いポイントに揃えます。
* **中央揃え：**&#x200B;選択したポイントを選択範囲の平均Heightに対して水平方向に揃えます。
* **下に揃える：**&#x200B;選択したポイントを最も低いポイントに水平に揃えます。
* **水平方向/垂直方向に分布：**&#x200B;選択した軸にポイントを分布します
* **水平方向/垂直方向に反転：**&#x200B;選択した軸に従って、選択したポイントを反転します。
* **水平方向/垂直方向にミラー：**&#x200B;選択した軸に従ってカーブ全体をミラーします

### キーボードショートカット

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>LMB +ドラッグ</b>

選択ボックスを描画します。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Shiftキーを押しながらドラッグ</b>

移動をX方向またはY軸に制限します。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/shift_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Alt + LMB +ドラッグ</b>

ハンドルを一時的に解除して、個別に移動します。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/alt_lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 曲線のフレーミングを調整する

ハンドラを微調整する際に、1つのハンドラがカーブビュー上を通過している場合があります。

その場合は、![](curve.resources/fit.png){width="20px"}ボタンを使用してサイズをコンテンツに合わせることができます。

「![](curve.resources/frame.png){width="20px"}」ボタンをクリックすると、ズームレベルが1にリセットされます。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/adjust_frame.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>


## 入力コネクター

|  |  |
| --- | --- |
| <b>入力</b> *グレースケール/カラー*&#x200B;プライマリ | 処理する画像。 |


## 例

*近日公開。*
