---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/gradient-map.html"
breadcrumb-title: ""
description: グラデーションマップノードを使用して、カラー化とエフェクトのグラデーションランプを使用してグレースケール値をカラーにマップします。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Gradient map
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: グラデーションマップ
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '1160'
ht-degree: 2%
---

# グラデーションマップ

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![アトミックノード:グラデーションマップ](../atomic-nodes.resources/comp_gradient.png "アトミックノード:グラデーションマップ"){width="200px"}

<b>イン：</b> アトミックノード

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

カスタムグラデーションを使用して、画像内のグレースケール値を再マップします。

このノードは二重の目的を果たします。単純に<b>として使用できます。 </b>グレースケールからカラーへの変換ノード、またはグレースケール入力をカスタムカラーランプにマッピングしてカラー化します。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="gradient-map.resources/gradient-map-tooltip.gif" alt="gradient-map tooltip" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

このノードは、複数のカラーを正確にマッピングするための、高度で機能豊富なグラデーションエディターを提供します。詳しくは、このページの[グラデーションエディター](#gradient-editor)セクションに移動してください。



|  |  |
| --- | --- |
| <b>カラーモード</b> *ブーリアン* | 出力モードをカラーまたはグレースケールに設定します。 |
| <b>グラデーションの追加</b> *ブーリアン* | [0, 1]の範囲外の繰り返し（タイル）またはクランプ値にグラデーションを設定します。 |
| <b>グラデーション</b> *グラデーションキーの配列* | 入力グレースケール値のマップに使用するカスタムグラデーションランプ。   同じ場所で編集するか、[グラデーションエディター](#gradient-editor)を使用できます。 |

## グラデーションエディター

このウィンドウには、グラデーションマップノードがグレースケール値をカラーにマッピングするために使用する参照グラデーションを編集するためのコントロールがあります。

グラデーションマップノードの<b>プロパティ</b>から開くには、次の手順を実行します。

* <b>グラデーションエディター</b>ボタンで「LMB」をクリックします。
* グラデーションバーのピンで「LMB」をダブルクリックします。 クリックしたピンがグラデーションエディターで自動選択されるので、その値を直接編集できます。

![グラデーションエディター](gradient-map.resources/image2017-2-17-16-13-5.png "グラデーションエディター")

### グラデーションピンを編集する

グラデーションのカラーとカラーの位置は、グラデーションバーに沿って配置されたピンによって制御されます。

各ピンは、グラデーションに沿った場所にカラーを設定します。

グラデーションの最初と最後のピンの前と後の部分は、それぞれピンのカラーに設定されます。

![グラデーションエディター – グラデーション表示](gradient-map.resources/image2017-2-17-17-27-46.png "グラデーションエディター – グラデーション表示")

ピンを編集するには、次のコントロールを使用できます。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>ピンの追加</b>

グラデーションバーのクリックした場所にピンを配置するには、グラデーションまたはその下の「LMB」をクリックします。

新しいピンは、その位置のグラデーションのカラーに設定されます。

</td>
<td style="border: 0;" valign="top">

![グラデーションエディター – ピンを追加](gradient-map.resources/move-pin.gif "グラデーションエディター – ピンを追加")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>ピンの移動</b>

LMBを押したまま、選択したピンをグラデーションバーに沿ってドラッグして移動します。

数値を選択し、<b>Position</b>パラメーターを使用して、ピンの位置を数値で設定することもできます。 位置は[0;1]の範囲の値です。0はグラデーションの開始で、1は終了です。

![グラデーションエディター – ピンの位置パラメーター](gradient-map.resources/image2015-8-27-13-56-2.png "グラデーションエディター – ピンの位置パラメーター")

</td>
<td style="border: 0;" valign="top">

![グラデーションエディター – ピンを移動](gradient-map.resources/movepin2.gif "グラデーションエディター – ピンを移動")

</td>
</tr>
</table>

複数のピンを選択した場合は、すべてを&#x200B;*同時に*&#x200B;移動できます。 動かしながら1つ以上のピンがグラデーションに到達して終了する場合、動きに使用するマウスボタンに応じて、次の2つのビヘイビアーを使用できます。

* <b>LMB:</b>のピンは最後に残ります。つまり、パスに到達すると、その場所にスタックされ、相対的な位置が変更されます。
* <b>MMB :</b>ピンがグラデーションの反対側にループして戻ります。つまり、相対的な位置は変更されません。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>ピンの削除</b>

ピンを選択してDeleteキーを押すか、ピンをグラデーションバーの外にドラッグして削除します。

</td>
<td style="border: 0;" valign="top">

![グラデーションエディター – ピンを削除](gradient-map.resources/removepin.gif "グラデーションエディター – ピンを削除")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>位置の反転</b>

選択したピンの位置をグラデーションで反転させます。

</td>
<td style="border: 0;" valign="top">

![グラデーションエディター：位置を反転](gradient-map.resources/invert.gif "グラデーションエディター：位置を反転")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>すべてクリア</b>

グラデーションバーのすべてのピンを削除します。

</td>
<td style="border: 0;" valign="top">

![グラデーションエディター – すべてを消去](gradient-map.resources/remove.gif "グラデーションエディター – すべてを消去")

</td>
</tr>
</table>

<b>色の反転</b>

このボタンをクリックすると、選択したピンのカラーが反転します。

<b>彩度を下げる</b>

このボタンをクリックすると、選択したピンに設定されているカラーの彩度が下がります。

### 補間モード

ピンを設定した後は、使用可能な補間モードを使用して、ある補間から次のピンへのカラーのトランジション方法を制御できます。

+++線形
デフォルトの補間モード：各ピンの間に単純なリニア補間を適用して、グラデーションを均一に進行させます。

+++

+++フラット正接
グラデーション間の変化をベジェ曲線（ピンがカーブのポイントになる）と見なすとき、これらのポイントが水平正接になります。

その結果、スムースステップ補間を想起させるトランジションが作成されます。

このモードを選択すると、<b>中点</b>パラメーターが有効になり、ポイント間の曲線の垂直中点の水平位置をオフセットできます。 これにより、「out」と「in」の正接の間のスケールが効果的に調整されます。

+++

+++スムーズ
各点間の補間曲線にスムージングを適用します。

このモードを選択すると、<b>Smoothness</b>パラメーターが有効になり、値0が<b>リニア</b>補間モードと等しい、スムージングの強さを調整できます。

+++

+++補間なし
カラーはピンの位置でのみ変化し、グラデーションバーに沿って次にピンするまで一定です。

これにより、カラー間のステップが困難になり、ピンによって設定されたカラーだけがグラデーションに存在することになります。

+++

### カラーピッカー

![グラデーションエディター – カラーピッカー](gradient-map.resources/image2017-2-17-18-21-29.png "グラデーションエディター – カラーピッカー")

カラーピッカーを使用すると、いくつかの方法でカラーを設定できます。

* <b>グラデーションと色相バー</b>

  <table>
  <tr style="border: 0;">
  <td style="border: 0;" valign="top">

  グラデーションのギズモと色相バーのノッチの位置を微調整してカラーを設定します。

  </td>
  <td style="border: 0;" valign="top">

  ![カラーピッカー – グラデーション領域と色相バー](gradient-map.resources/colorpalette.gif "カラーピッカー – グラデーション領域と色相バー")

  </td>
  </tr>
  </table>

* <b>RGB、HSV、Alphaのスライダー</b>

  <table>
  <tr style="border: 0;">
  <td style="border: 0;" valign="top">

  RGB、HSV、Alphaの各スライダーを使用すると、スライダーを微調整したり、数値を直接設定したりして、カラーを正確に設定できます。

  または、スライダーの下にある専用入力フィールドのhexcodeを使用します。

  </td>
  <td style="border: 0;" valign="top">

  ![カラーピッカー – RGB、HSV、Alphaスライダー](gradient-map.resources/image2017-2-17-18-31-41.png "カラーピッカー – RGB、HSV、Alphaスライダー")

  </td>
  </tr>
  </table>

* <b>画面で選択</b>

  <table>
  <tr style="border: 0;">
  <td style="border: 0;" valign="top">

  <b>選択</b>ボタンを使用し、画面内の任意の場所をクリックして、その場所で色をサンプリングします。

  </td>
  <td style="border: 0;" valign="top">

  ![カラーピッカー – 画面で選択](gradient-map.resources/pick.gif "カラーピッカー – 画面で選択")

  </td>
  </tr>
  </table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

選択したカラーがカラーサムネールの上半分にプレビューされます。\
下半分は以前使用したカラーを表示します。 「LMB」をダブルクリックして、微調整したカラーを元に戻します。

</td>
<td width="16.67%" style="border: 0;" valign="top">

![カラーピッカー – カラーを元に戻す](gradient-map.resources/image2015-8-27-14-40-39.png "カラーピッカー – カラーを元に戻す")

</td>
</tr>
</table>

複数のピンを選択すると、RGB、HSV、Alphaの各スライダーがデルタ(Δ)スライダーに変わります。つまり、これらのスライダーは、各ピンの値を同じ量だけオフセットするために使用されます。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

また、カラーサムネールの下には次の機能がボタンとして表示されます。

<b>反転：</b>色を負の値に切り替えます。

<b>グレー：</b>色の彩度を下げます。

<b>コピー&#x200B;</b>*:*&#x200B;現在選択されている色をクリップボードにコピーします。

<b>貼り付け：</b>現在クリップボードにある色に切り替えます。

<b>sRGB</b>: sRGBカラースペースを使用して色を表示します。 無効にすると、リニアカラースペースが使用されます。

<b>浮動小数:</b>RGB、HSV、およびAlphaのスライダー値を浮動小数点で表示します。

</td>
<td width="25.00%" style="border: 0;" valign="top">

![カラーピッカー – ボタン](gradient-map.resources/invert2.gif "カラーピッカー – ボタン")

</td>
</tr>
</table>

### グラデーションスポイト

グラデーションスポイトツールは、このノードが提供する最も便利な機能の1つです。参照画像に線を描画するだけで複雑なグラデーションを作成できます。

![グラデーションエディター – グラデーションピッカー](gradient-map.resources/pickgradient.gif "グラデーションエディター – グラデーションピッカー")

<b>精度</b>スライダーを使用すると、キーの数を増やしたり減らしたりして、新しく作成したグラデーションを調整できます。値が小さいほど、選択した値に一致するグラデーションの精度が高くなります。

## 入力コネクター

|  |  |
| --- | --- |
| <b>入力</b> *グレースケール*&#x200B;プライマリ | 処理されるグレースケールイメージ。 |


## 例

*近日公開。*
