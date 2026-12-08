---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/constant-nodes.html"
breadcrumb-title: ""
description: Substance 3D Designer関数グラフの定数ノードにアクセスして、定数値とパラメーターを定義します。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Constant
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 定数
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '582'
ht-degree: 0%
---

# 定数

定数ノードは、Substance関数グラフ内で使用する静的な値を作成する手段です。 [変数](../../../../function-graphs/variables/variables.md)とは異なり、これらの変数は外部で変更できません。

さらに、このページでは、各データタイプと一般的なユースケースに関する追加情報も提供します。

## 整数

定数整数は整数を生成し、1段階になります。

[浮動小数](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md)に変換できます。これは、加算、減算、単純な比較よりも複雑な処理を行う場合に推奨されます。

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![整数の種類アイコン](constant-nodes.resources/fn-constant-integer.png "整数の種類アイコン")

</td>
<td width="80%" style="border: 0;" valign="top">

**整数**

整数は1つのコンポーネントで構成されます。 次のような選択を行う際に索引として便利です。

* ドロップダウンメニューとして表示されるオプションを選択します。 （[このページ](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)の&#39;ドロップダウンリスト&#39;を参照）
* [マルチスイッチ](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md)ノードの入力を選択しています。

>[!IMPORTANT]
>
> パラメーター関数の&#x200B;**負の整数**&#x200B;は&#x200B;*サポートされていません*。 回避策については、[技術的な問題]の[このページ](../../../../technical-issues/parameters-not-working/parameters-not-working-as-expected.md)を参照してください。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![整数2の種類アイコン](constant-nodes.resources/fn-constant-integer2.png "整数2の種類アイコン")

</td>
<td width="80%" style="border: 0;" valign="top">

**整数2**

整数2ノードは、`(X, Y)`個のコンポーネントを持つ静的2個のコンポーネント整数ベクトルを生成します。\
たとえば、[Tile Generator](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/tile-generator/tile-generator.md)のXとYの2Dタイリングを設定するために使用されます。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![整数3の種類アイコン](constant-nodes.resources/fn-constant-integer3.png "整数3の種類アイコン")

</td>
<td width="80%" style="border: 0;" valign="top">

**整数3**

整数3ノードは、`(X, Y, Z)`個のコンポーネントを持つ静的3個のコンポーネント整数ベクトルを生成します。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![整数4の種類アイコン](constant-nodes.resources/fn-constant-integer4.png "整数4の種類アイコン")

</td>
<td width="80%" style="border: 0;" valign="top">

**整数4**

整数4ノードは、`(X, Y, Z, W)`個のコンポーネントを持つ静的な4個のコンポーネント整数ベクトルを生成します。

</td>
</tr>
</table>

## 浮動小数

定数浮動小数は、整数ではなく小数を生成します。つまり、小数点以下の記号の後に常に値が表示され、1より小さいステップ単位で増減できます。 （デフォルト： 0.01）

[浮動小数は整数](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md)に変換できますが、最も近い整数に切り上げまたは切り捨てられるため、データと精度が失われます。

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![浮動小数の種類アイコン](constant-nodes.resources/fn-constant-float.png "浮動小数の種類アイコン")

</td>
<td width="80%" style="border: 0;" valign="top">

**浮動小数**

浮動小数は1つの構成要素を持ち、簡潔さのために名前から(1)が省略されています。 浮動小数は非常に一般的で、スライダーや角度の形で正確に制御する必要があるあらゆる値に使用されます。\
ほとんどすべてのノードのパラメータに含まれています。 また、グレースケール値にもこのデータ型が適しています。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![浮動小数2の種類アイコン](constant-nodes.resources/fn-constant-float2.png "浮動小数2の種類アイコン")

</td>
<td width="80%" style="border: 0;" valign="top">

**浮動小数2**

浮動小数2ノードは、静的2成分浮動小数ベクトルを生成する。 コンポーネント名は`X, Y`です。\
これは、[サンプリング座標](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md)および[変換オフセット](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/transforms.md)に使用されます

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![浮動小数3の種類アイコン](constant-nodes.resources/fn-constant-float3.png "浮動小数3の種類アイコン")

</td>
<td width="80%" style="border: 0;" valign="top">

**浮動小数3**

浮動小数3ノードは、静的3成分浮動小数ベクトルを生成する。 コンポーネント名は`X,Y,Z`です。\
主に[3Dスケール座標](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/cube-3d/cube-3d.md)を表すために使用され、Alphaデータを使用せずにカラーを保存する簡単な方法として使用されます。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![浮動小数4の種類アイコン](constant-nodes.resources/fn-constant-float4.png "浮動小数4の種類アイコン")

</td>
<td width="80%" style="border: 0;" valign="top">

**浮動小数4**

浮動小数4は、静的4成分浮動小数ベクトルを生成する。コンポーネント名は`X,Y,Z,W`である。\
[カラー情報を保存して設定する方法をお勧めします。XYZWデータはRGBA値を表します。](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md)

</td>
</tr>
</table>

## その他

Substance関数グラフの内部には、ブール型と文字列という2つのデータ型が存在します。 Designerバージョン6では、文字列は[Text](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md)ノードと共に導入されました。

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![ブーリアン型アイコン](constant-nodes.resources/fn-constant-boolean.png "ブーリアン型アイコン")

</td>
<td width="80%" style="border: 0;" valign="top">

**ブーリアン**

ブーリアンは最も単純なデータ型で、2つの状態（`True`または`False`、`1`または`0`）しか知りません。\
これは白のカラーで表されます。 [キャスト](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md)または[論理ノード](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md)を使用せずに、ブーリアンと整数を交換することはできません。

これは、[If/Elseノード](../control-nodes/control-nodes.md#ifelse)を使用して、関数またはグラフのフローを制御するための優れた方法です。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![文字列型アイコン](constant-nodes.resources/fn-constant-string.png "文字列型アイコン")

</td>
<td width="80%" style="border: 0;" valign="top">

**文字列**

文字列ノードは、静的な文字列（テキストの一部）を生成します。\
通常、他の関数ノードとあまり併用できません。 主な目的は、[テキストノード](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md)の最終出力として機能することです。

</td>
</tr>
</table>
