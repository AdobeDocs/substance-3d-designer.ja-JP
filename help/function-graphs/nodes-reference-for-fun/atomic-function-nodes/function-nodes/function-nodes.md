---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/function-nodes.html"
breadcrumb-title: ""
description: Substance 3D Designer関数グラフの関数ノードにアクセスして、カスタム関数グラフを呼び出して実行します。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Function
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 関数
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '408'
ht-degree: 0%
---

# 関数ノード

関数ノードは、入力値を表す数学関数に従って変形します。

これらの入力コネクターは通常は入力されませんが、すべての値の型をサポートしているわけではありません。

## ノードリスト

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Powノードアイコン](function-nodes.resources/Pow_Node.jpg "Powノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**捕虜**

2番目の入力の累乗値に引き上げられた最初の入力を返します： `X^Y`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![2Powノードアイコン](function-nodes.resources/2Pow_Node.jpg "2Powノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**2Pow**

入力値`2^X`の累乗に2を返します

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![平方根ノードアイコン](function-nodes.resources/SquareRoot_Node.jpg "平方根ノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**平方根**

入力値`√X`の平方根を返します

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![指数ノードアイコン](function-nodes.resources/Exponential_Node.jpg "指数ノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**指数**

入力値の指数値を返します： `e^X`\
`e`は約2.7182818です。

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![対数ノードアイコン](function-nodes.resources/Logarithm_Node.jpg "対数ノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**対数**

入力値`ln(X)`の自然対数を返します

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![対数ベース2ノードアイコン](function-nodes.resources/LogarithmBase2_Node.jpg "対数ベース2ノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**対数の底2**

2を底とする入力値の対数を返します： `log2(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![絶対ノードアイコン](function-nodes.resources/Absolute_Node.jpg "絶対ノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**絶対**

入力の絶対値を返します： `abs(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ceilノードアイコン](function-nodes.resources/Ceil_Node.jpg "Ceilノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**Ceil**

入力値を切り上げます。 X以上の最小整数値を返します： `ceil(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![下限ノードアイコン](function-nodes.resources/Floor_Node.jpg "下限ノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**下限**

入力値を切り捨てます。 X以下の最大整数値を返します： `floor(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![リニア補間ノードアイコン](function-nodes.resources/LinearInterpolation_Node.jpg "リニア補間ノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**リニア補間**

浮動小数値の関数で2つの値のリニア補間を返します： `(1 - X) * A + X * B`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![最小ノードアイコン](function-nodes.resources/Minimum_Node.jpg "最小ノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**最小**

2つの入力値のうち最も小さい値を返します： `min(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![最大ノードアイコン](function-nodes.resources/Maximum_Node.jpg "最大ノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**最大**

2つの入力値のうち最大値を返します： `max(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![コサインノードアイコン](function-nodes.resources/Cosine_Node.jpg "コサインノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**コサイン**

入力値のコサインをラジアンで返します： `cos(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![サインノードアイコン](function-nodes.resources/Sine_Node.jpg "サインノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**サイン**

入力値のサインをラジアンで返します： `sin(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![正接ノードアイコン](function-nodes.resources/Tangent_Node.jpg "正接ノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**正接**

入力値の正接をラジアンで返します： `tan(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![逆正接 2ノードアイコン](function-nodes.resources/ArcTangent2_Node.jpg "逆正接 2ノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**円弧正接 2**

入力された2Dベクトルと水平間の角度を返します。

**デカルト**&#x200B;関数の逆数です。\
通常の`atan2`関数のように、入力ベクトルのXおよびYコンポーネントを切り替える必要はありません。

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![絶対ノードアイコン](function-nodes.resources/Absolute_Node.jpg "絶対ノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**デカルト**

極座標を直交座標に変換します。

**Arc 正接 2**&#x200B;関数の逆数です： `Length * Float2(cos(Angle), sin(Angle))`\
極座標は原点からの距離で、水平からの角度はラジアンです。

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![ランダムノードアイコン](function-nodes.resources/Random_Node.jpg "ランダムノードアイコン")

</td>
<td width="75%" style="border: 0;" valign="top">

**ランダム**

0から入力値`X`までの間のランダムな値を返します

</td>
</tr>
</table>
