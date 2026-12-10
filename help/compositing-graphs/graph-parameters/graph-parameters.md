---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/substance-compositing-graphs/graph-parameters.html"
breadcrumb-title: ""
description: Substance 3D Designerでマテリアルパラメーターを作成および管理し、グラフのプロパティとビヘイビアーを制御する方法について説明します。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Graph parameters
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: グラフパラメーター
user-guide-description: ""
user-guide-title: ""
source-git-commit: d4c661f684d4f1b5e6a62a3efc712310b6943785
workflow-type: tm+mt
source-wordcount: '1492'
ht-degree: 1%
---

# グラフパラメーター

<b>Substance グラフ</b>の標準パラメーターについて説明します。

グラフには、変更可能なパラメータがいくつかあります。 グラフの&#x200B;*空きスペース*&#x200B;をクリックするか、<b>エクスプローラー</b>パネルの&#x200B;*グラフ項目*&#x200B;をクリックして、空きスペースを見つけることができます。 その後、パラメーターがパラメータービューに表示されます。

<a name="base-parameters"></a>

## ベースパラメーター

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

このセクションには、*含まれているすべてのノード*&#x200B;に影響するパラメーターが含まれています。

実際、&#39;親に相対的&#39; [継承メソッド](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)に設定された基本パラメーターを持つこのグラフ内のすべてのノードは、*グラフの*&#x200B;基本パラメーターから値を取得します。

同様に、グラフの基本パラメーター値は、そのグラフが使用されているコンテキストによって異なります。

</td>
<td style="border: 0;" valign="top">

![基本パラメーター](graph-parameters.resources/doc-graph-props-base-params.png "基本パラメーター"){width="512px" zoomable="yes"}

</td>
</tr>
</table>

例えば、グラフが別のグラフでインスタンス化として使用されている場合、その基本パラメーターでは、デフォルトで「入力に対して相対」継承方式が使用されます。 つまり、プライマリ入力に接続されているノードから値を取得します。 （[オーバーライド](#input-parameters)されていない場合）

ほとんどの場合、継承はこれらの値を定義し、グラフ全体でこれらの値がどのように変化するかを決定する上で重要な役割を果たします。 したがって、これらのパラメーターを使用する前に、[グラフの継承](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)について十分に理解しておくことを強くお勧めします。

|                      |                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|:---------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <b>出力サイズ</b> | このパラメーターを使用すると、グラフ内の画像の&#x200B;*基本解像度*&#x200B;を選択できます。  次を使用します <div><img data-preserve-html="true" height="22" src="graph-parameters.resources/props-output-size-lock.jpg"/></div> サイズを調整するときに、高さの値と幅の値が一致して画像の正方形を維持するには、ロックボタンを使用します。<br><br>*デフォルト: (0,0) -親に相対的* [詳細](../../compositing-graphs/output-size/output-size.md) |
| <b>出力形式</b> | グラフで&#x200B;*基本ビット深度*&#x200B;を次の選択肢から選択できます：<ul data-preserve-html="true"><li data-preserve-html="true">8ビット</li><li data-preserve-html="true">16ビット</li><li data-preserve-html="true">HDR低精度16F（16ビット浮動小数点）</li><li data-preserve-html="true">HDR High Precision 32F（32ビット浮動小数点）</li></ul>*既定： 8ビット/チャンネル – 親に相対的* |
| <b>ピクセルサイズ</b> | ピクセルサイズを定義します。 **幅**&#x200B;と&#x200B;**Height**&#x200B;の両方の値を&#x200B;**1**&#x200B;に設定しておくことをお勧めします。*既定： (1,1) -親に相対的* |
| <b>タイリングモード</b> | 次のオプションから、グラフの基本&#x200B;*タイリングモード*&#x200B;を定義します：<ul data-preserve-html="true"> <li data-preserve-html="true">タイリングなし</li> <li data-preserve-html="true">水平方向タイリング</li> <li data-preserve-html="true">垂直方向タイリング</li> <li data-preserve-html="true">水平および垂直方向の水平および垂直タイリング</li> </ul>*既定：縦と横のタイリング-親に相対的* |
| <b>ランダムシード</b> | グラフのベース&#x200B;*ランダムシード*&#x200B;を定義します。  次を使用します <div><img data-preserve-html="true" height="22" src="graph-parameters.resources/prop-randomise.jpg"/></div> 新しいランダム値をランダムシードに割り当てるボタン。<br><br>*既定： 0 -親に相対的* |

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

<a name="attributes"></a>

## 属性

<b>属性</b>セクションには、グラフの&#x200B;*メタデータ*&#x200B;が含まれています。このメタデータは、作成者の設計に従ってグラフを&#x200B;*識別*、*分類*&#x200B;および&#x200B;*適用*&#x200B;するための情報を提供します。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![グラフ属性](graph-parameters.resources/doc-graph-props-attributes.png "グラフ属性"){zoomable="yes"}

</td>
</tr>
</table>

+++属性のリスト

|                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|:---------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **識別子** | これはグラフの名前であり、*一意*&#x200B;である必要があります。同じパッケージ内に同じ<b>識別子</b>を持つグラフを複数持つことはできません。 [エクスプローラー](../../interface/the-explorer-window/the-explorer-window.md)パネルでグラフの&#x200B;*名前*&#x200B;として使用されています。<br><br>*注意：* 識別子 *を空の文字列*&#x200B;にすることはできません。 空の文字列は自動的に`_`または`Substance_graph`に置き換えられます。 この値には次の文字を&#x200B;*のみ*&#x200B;使用できます： *`A-Z, 1-9, @$%[{]}_-`.* 許可されていない文字は自動的に`_`に置き換えられます。<br><br>*既定： New\_user、またはグラフ作成時にグラフによって設定されます* |
| **ラベル** | <b>ラベル</b>は、<b>識別子</b>の代わりに使用され、*ユーザー向け*&#x200B;のシナリオ（例： [ライブラリ](../../interface/the-library/the-library.md)エントリまたは[インスタンス化](../creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)ラベル）で&#x200B;*名前*&#x200B;のグラフを表示して読みやすくします。  ラベルは&#x200B;*一意ではない*&#x200B;ことができ、特殊文字を含めることができます。<br><br>*ヒント：*&#x200B;グラフの名前を変更する場合（例： [エクスプローラー](../../interface/the-explorer-window/the-explorer-window.md)）、そのラベルも変更できます！<br><br>*既定：空* |
| **型** | <b>型</b>は、[グラフ](../../compositing-graphs/substance-compositing-graphs.md)の目的を定義するために使用されます。 主に、[&#39;送信&#39;相互運用性機能](../../interface/the-explorer-window/send-to-interoperability/send-to-interoperability.md)を対象としています。 |
| **マテリアルモデル** | グラフのマテリアルモデルを設定すると、モデルに一致するシェーダー *が利用可能な場合は、3D ビュー内で適切なシェーダーが使用されるようになります。<br>例：* 3D ビュー内の`OpenPBR v1.1` マテリアルモードを含むグラフを表示すると、対象マテリアルの`OpenPBR Surface` シェーダーが選択されます。<br><br>一致するシェーダーが見つからない場合、またはグラフのモデルが`Undefined`に設定されている場合、シェーダー内の対象マテリアルに使用される3D ビューは&#x200B;*変更されていません*&#x200B;です。 |
| **物理サイズ** | この値は、*物理ワールド*&#x200B;のテクスチャの次元をX （長さ）、Y （幅）、Z (Height)で指定します。 したがって、それは本質的にグラフで生成されるマテリアルと関係しています。 物理サイズを使用すると、たとえば、<b>2D ビュー</b>と<b>3D ビュー</b>でテクスチャを適切な割合で表示できます。<br><br>*ヒント：* Substance グラフの物理サイズは、$physicalsize [組み込み変数](../../function-graphs/variables/system-variables/system-variables.md).<br><br>*を使用して、そのグラフ内の任意のSubstanceに適用されたノード関数グラフの浮動小数3値として取得できます。*&#x200B;注意： **Z**&#x200B;値は2&rbrace;現在、*には3&rbrace;**3D ビュー**。*&#x200B;このため、マテリアルの&#x200B;**Heightスケール**&#x200B;の値は、**heightscale**&#x200B;の使用量に設定された&#x200B;**Output**&#x200B;ノードを使用するか、直接&#x200B;**マテリアルのプロパティ**&#x200B;で設定する必要があります。<br><br>*既定： (0,0,0)* |
| **アイコン** | この領域では、**ライブラリ**&#x200B;がこのグラフのエントリを表示するために使用する&#x200B;*アイコン*&#x200B;を定義できます。 （SBSとSBSARの両方として） [Substance 3D Painter](https://www.adobe.com/jp/products/substance3d-painter.html)のシェルフなど、他の状況でも使用されます。 この領域には次のオプションがあります。<ul data-preserve-html="true"> <li data-preserve-html="true"><b>参照</b>:アイコンとして使用する<i>既存のイメージ</i>のシステムファイルを参照できます</li> <li data-preserve-html="true"><b>生成</b>: <a href="../../interface/3d-view/3d-renderers/3d-renderers.md">社内の3Dレンダラー</a>を使用してアイコンを生成します</li> <li data-preserve-html="true"><b>貼り付け</b>：現在<i>クリップボード</i>にある画像データをアイコンとして貼り付けることができます</li> <li data-preserve-html="true"><b>削除</b>：このオプション<i>既存のアイコンを削除</i>し、アイコンスロット<i>を空のままにします</i></li></ul>*注意1:* 「**生成**」オプションでは、グラフの&#x200B;**物理サイズ**&#x200B;を使用して、ディスプレイスメント効果の`Height scale`値が特定されます。 使用法が`physicalSize`に設定された&#x200B;**Output**&#x200B;ノードがグラフに存在する場合は、この出力が使用されます。 このような出力が存在しない場合は、グラフの&#x200B;**Attributes**&#x200B;の値が代わりに使用されます。 属性の値が(0,0,0)の場合、デフォルト値の10が使用されます。<br><br>*注意2:*&#x200B;ライブラリでアイコンが定義されていない場合は、代わりにグラフの&#x200B;*最初の出力画像*&#x200B;が使用されます。<br><br>*既定：空* |
| **パッケージ** | このグラフーが属する&#x200B;**パッケージ**&#x200B;の&#x200B;*絶対*&#x200B;ファイル名。**フォルダー**&#x200B;ボタンを使用すると、この場所で新しいシステム&#x200B;*ファイルブラウザーウィンドウ*&#x200B;を開くことができます。*既定：パッケージのファイル名/パッケージが保存されていない場合は空になります* |
| **SBSARで表示** | これは、グラフの&#x200B;**パッケージ**&#x200B;から公開された&#x200B;**SBSAR**&#x200B;ファイルでグラフーとその出力を&#x200B;*閲覧*&#x200B;できるかどうかを制御します。これは、パッケージ内の一部のグラフがパッケージのメイングラフの&#x200B;*サブグラフ*&#x200B;としてのみ使用され、**SBSAR**&#x200B;に&#x200B;*が表示されない*&#x200B;場合に便利です。*既定：はい* |
| **ライブラリに表示** | パッケージが&#x200B;**ライブラリ**&#x200B;によって&#x200B;*監視*&#x200B;されている場所に格納されている場合に、**ライブラリ**&#x200B;の&#x200B;*表示可能*&#x200B;にする必要があるかどうかを指定します。*既定：プロジェクト設定の[ライブラリ]タブで設定します* |
| **説明** | これは、グラフの&#x200B;*説明テキスト*&#x200B;です。これは、**Library**&#x200B;のグラフエントリの&#x200B;*tooltip*、このグラフの&#x200B;**Instance**&#x200B;ノード、および既存の&#x200B;**Software Integration**&#x200B;を持つSubstanceに表示されます。*既定：空* |
| **カテゴリ** | このフィールドでは、**ライブラリ**&#x200B;のこのグラフ項目に&#x200B;*カテゴリ*&#x200B;を設定できます。*既定：空* |
| **作成者** | このフィールドを使用して、作成者の&#x200B;*名前*&#x200B;を入力できます。*既定：空* |
| **作成者URL** | このフィールドでは、*URL*&#x200B;を入力できます（例：作成者のWebサイト）。*既定：空* |
| **タグ** | このフィールドを使用して独自の&#x200B;*タグ*&#x200B;を追加し、グラフの&#x200B;*検索性*&#x200B;と&#x200B;*検出可能性*&#x200B;を向上させることができます。*既定：空* |
| **グループ** | ノードメニューの項目のグループ化を有効にします。 共通の「グループ」値を共有するグラフやビットマップなどのリソースは、グループの名前が付けられたセクションにグループ化されます。 *既定：空* |
| **ユーザーデータ** | このフィールドを使用して、独自の追加データを追加できます。 これは、サードパーティソフトウェアでのカスタム統合に便利です。 Substance 3D PainterおよびSamplerでは、このuserdataを使用して特定のビヘイビアーを設定します。*デフォルト：空* |
| **テンプレートデータ** | グラフをテンプレートとして使用する場合、この属性は[テンプレートのcategoryおよびsubtitle](../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md)を設定します。 2つのサブタイトルは完全に区切られています： &lt;category>;&lt;subtitle> <br><br>*Default: Empty* |

+++
<a name="input-parameters"></a>

## 入力パラメーター

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

[表示されるパラメーター](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)を含む、グラフに固有のすべてのパラメーターは[管理](../../compositing-graphs/manage-parameters/manage-parameters.md)されており、ここで編集およびプレビューできます。

[パラメータープリセット](../../compositing-graphs/manage-parameters/parameter-presets/parameter-presets.md)は、一部またはすべてのパラメーターに対して作成することもできます。

</td>
<td style="border: 0;" valign="top">

![入力パラメーター](graph-parameters.resources/doc-graph-props-input-parameters.png "入力パラメーター"){zoomable="yes"}

</td>
</tr>
</table>

+++基本パラメータをオーバーライドする
別のグラフのグラフを[インスタンス化](../creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)として使用する場合、その新しいインスタンス化の基本パラメーターの既定値を制御できます。

「入力パラメーター」セクションの上部にあるハンバーガーメニューを開き、「ベースパラメーターのオーバーライド」サブメニューに移動して、任意のデフォルト値を設定するベースパラメーターを選択します。

選択したパラメーターのエディターが、入力パラメーターーのリストの上に表示されます。 その後、値と[継承方式](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)を必要に応じて調整できます。

+++

>[!IMPORTANT]
>
> [コンテキスト内の編集](../../interface/preferences-window/preferences-window.md)を使用している場合、<b>プレビュー</b>および<b>プリセット</b>タブが無効になります。

<a name="inputs"></a>

## 入力

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

このパートでは、すべてのグラフの[Input](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md)ノードが一覧表示されます。

各項目の一番左にあるハンドルをドラッグ&amp;ドロップして、項目を並べ替えることができます。

</td>
<td style="border: 0;" valign="top">

![入力](graph-parameters.resources/doc-graph-props-inputs.png "入力"){zoomable="yes"}

</td>
</tr>
</table>

<a name="outputs"></a>

## 出力

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

この部分では、すべてのグラフの[Output](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)ノードです。

各項目の一番左にあるハンドルをドラッグ&amp;ドロップして、項目を並べ替えることができます。

</td>
<td style="border: 0;" valign="top">

![出力](graph-parameters.resources/doc-graph-props-outputs.png "出力"){zoomable="yes"}

</td>
</tr>
</table>
