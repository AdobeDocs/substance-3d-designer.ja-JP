---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence-nodes.html"
breadcrumb-title: ""
description: FXMapでSetSequenceノードを使用して、シーケンシャルパターンとプロシージャルのバリエーションを作成する方法について説明します。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > FXMaps > Using Functions in FXMaps > Using the SetSequence nodes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: SetSequenceノードの使用
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '775'
ht-degree: 0%
---

# Set/Sequenceノードの使用

このページでは、**Set**&#x200B;および&#x200B;**Sequence**&#x200B;ノードについて説明し、**FX-Maps**&#x200B;のコンテキストでの使用例を示します。

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## 概要

**FX-Maps**&#x200B;で関数を使用しているときに、パラメーターの[Substance関数グラフ](../../../../function-graphs/the-function-graph/the-function-graph.md)から値を出力する必要がある場合があります。その場合、*別のパラメーターに使用できます。* ただし、既定では、Substance関数グラフは&#x200B;*one*&#x200B;値（関連するパラメーターを制御する値）のみを出力します。

</td>
<td width="40%" style="border: 0;" valign="top">

![ノードの設定とシーケンス](using-the-set-sequence-nodes.resources/image2017-3-17-15-5-5.png "ノードの設定とシーケンス")

</td>
</tr>
</table>

この場合、**Set**&#x200B;と&#x200B;**Sequence**&#x200B;ノードの組み合わせを使用して、単一または複数の関数全体で変数を制御できます。

このプロセスには、次の2つの手順が含まれます。

1. **Set**&#x200B;ノードを使用すると、新しい変数を作成して、別の場所に呼び出して値を割り当てることができます。
1. **シーケンス**&#x200B;ノードを使用して、手順1のロジック全体の&#x200B;*実行してから、グラフの別の分岐*&#x200B;を実行します（たとえば、現在のグラフで期待される値を実際に出力する際に関与したロジック）

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

## 「設定」ノード

**Set**&#x200B;ノードでは、新しい変数を設定し、ノードの&#x200B;*input*&#x200B;に接続された型と値を割り当てることができます。

変数の&#x200B;*名前*&#x200B;は、ユーザーによってノードのプロパティに入力されます。

既定では、このノードによって設定された変数は、このSubstance関数グラフの&#x200B;*親*&#x200B;のスコープ内（関数で定義されたパラメーターをホストするノードなど）で&#x200B;*のみ*&#x200B;アクセスできます。

</td>
<td width="25%" style="border: 0;" valign="top">

![ノードの設定](using-the-set-sequence-nodes.resources/image2017-3-17-15-12-52.png "ノードの設定")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

この例では、変数名が`myVariable`に設定されており、その値は&#x200B;**1**&#x200B;です。

</td>
<td width="40%" style="border: 0;" valign="top">

![ノードの例の設定](using-the-set-sequence-nodes.resources/image2018-8-30-17-45-35.png "ノードの例の設定"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

## シーケンスノード

**シーケンス**&#x200B;ノードでは、*最初の分岐が完全に実行されてから2番目の分岐*&#x200B;が実行されるようにすることで、Substance関数グラフの&#x200B;*実行フロー*&#x200B;を制御できます。

*2番目の分岐*&#x200B;の出力は、ノードの出力に渡されます。

</td>
<td width="25%" style="border: 0;" valign="top">

![シーケンスノード](using-the-set-sequence-nodes.resources/image2017-3-17-15-17-38.png "シーケンスノード")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

この例では、**Sequence**&#x200B;ノードがグラフの出力として設定されます。 したがって、関数の出力は、**浮動小数**&#x200B;ノードによって出力される&#x200B;**0.5**&#x200B;値になります。

ただし、その前に、**myVariable**&#x200B;変数はfloat値&#x200B;**1.0**&#x200B;で設定されます。 この変数は、ノードのコンテキスト内の&#x200B;*他の場所*&#x200B;で使用できます。

</td>
<td width="40%" style="border: 0;" valign="top">

![シーケンスノードの例](using-the-set-sequence-nodes.resources/image2018-8-30-17-49-41.png "シーケンスノードの例"){zoomable="yes"}

</td>
</tr>
</table>

**シーケンス**&#x200B;のノードを&#x200B;*チェーン*&#x200B;して、グラフの実行フローを制御できます。

たとえば、これらのアクションを&#x200B;*特定の順序で*&#x200B;実行しながら、最初に変数を&#x200B;*設定*&#x200B;し、後でその値を&#x200B;*更新*&#x200B;し、その後で最終値を&#x200B;*読み取り*&#x200B;することができます。

![シーケンスノードチェーン](using-the-set-sequence-nodes.resources/image2018-8-30-17-52-27.png "シーケンスノードチェーン"){width="80%" zoomable="yes" align="center"}

## 変数の表示

宣言された変数はどこからでも&#x200B;*アクセス可能*&#x200B;ではないことに注意してください。\
親レベルで宣言された変数は子レベルでアクセスできますが、逆は&#x200B;*trueではありません*。

したがって、ノード内の変数セットはグラフレベルでは&#x200B;*アクセスできません*。一方、ノードのパラメーター関数では、グラフのレベル&#x200B;*でアクセスできます*。

たとえば、この規則は&#x200B;*パラメーターの表示*&#x200B;のコアです。表示には実際に次の手順が含まれます。

1. 入力パラメーターの作成
1. パラメータのSubstance関数グラフでアクセスする
1. 関数の出力としての値の設定

### 例

小さな例を作成しましょう。<b>象限</b>のノードの<b>回転</b>の値を、**カラー/輝度**&#x200B;の値の影響を受けたいと考えます。輝度が明るいほど、回転が大きくなります。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

**Color/Luminosity**&#x200B;パラメーター関数ですべての計算を行います。 このパラメーターは&#x200B;*最初*&#x200B;に計算されるため、このパラメーターに設定されているすべての変数を他のノードパラメーターで使用できます。

</td>
<td width="50%" style="border: 0;" valign="top">

![象限のプロパティ](using-the-set-sequence-nodes.resources/image2018-8-30-18-1-6.png "象限のプロパティ"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

この関数は単純になります。輝度は&#x200B;**0**&#x200B;から&#x200B;**1**&#x200B;の間のランダムな値で、この値は`myRotation`変数に保存され、関数の出力として値を設定します。

つまり、**Color/Luminosity**&#x200B;パラメーターの値はランダムな&#x200B;*および*&#x200B;で、`myRotation`変数に格納されます。

**Position**&#x200B;プロパティは既にランダムな値によって定義されています。また、**Iterate**&#x200B;ノードを使用して、ランダムに配置された複数のパターンを取得します。

</td>
<td width="50%" style="border: 0;" valign="top">

![象限の色/輝度の関数](using-the-set-sequence-nodes.resources/image2018-8-30-18-4-46.png "象限の色/輝度の関数"){zoomable="yes"}

</td>
</tr>
</table>

![パターンの散布量](using-the-set-sequence-nodes.resources/image2018-8-30-18-5-30.png "パターンの散布量"){align="center"}

<table style="border: 0; table-layout: fixed;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

`myRotation`変数が存在し、値が設定されたので、**Pattern Rotation**&#x200B;プロパティのSubstance関数グラフにアクセスします。

</td>
<td width="50%" style="border: 0;" valign="top">

![パターン回転のパラメーター関数メニュー](using-the-set-sequence-nodes.resources/image2018-8-30-18-7-57.png "パターン回転のパラメーター関数メニュー")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

関数では、**Get 浮動小数**&#x200B;ノードを使用して`myRotation`パラメーターの値を読み取り（変数にfloat値が含まれていることがわかっています）、それを関数の出力として設定します。

輝度も回転を制御するようになりました。

</td>
<td width="25%" style="border: 0;" valign="top">

![パターンの回転の浮動小数点出力を取得](using-the-set-sequence-nodes.resources/image2018-8-30-18-10-58.png "パターンの回転の浮動小数点出力を取得")

</td>
</tr>
</table>


![パターンを回転](using-the-set-sequence-nodes.resources/image2018-8-30-18-12-25.png "パターンを回転"){align="center"}
