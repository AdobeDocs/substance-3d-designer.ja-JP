---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/function-graphs/the-function-graph.html"
breadcrumb-title: ""
description: カスタム関数や再利用可能なノードネットワークを作成するためのDesignerのSubstance関数グラフについて説明します。
helpx_creative_field: ""
helpx_description: Designer > Substance function graphs > The Substance function graph
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Substance関数グラフ
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '395'
ht-degree: 0%
---

# グラフとの類似点

一見すると、Substance機能グラフはSubstanceグラフに非常に似ており、ワークフローもほとんど同じです。

![Substance関数のグラフ](the-function-graph.resources/image2015-12-18-11-29-28.png "Substance関数のグラフ")

## ナビゲーションは類似しています

Substance関数グラフでは、Substanceグラフの場合と同様にノードを作成および編成できます。

ノードには、次の方法でアクセスできます。

* ライブラリから
* スペースバーまたはTabキー
* 右クリックして[ノードを追加]メニューを使用する

### ワークフローは類似しています

グラフの場合と同様に、一連のノードをチェーン接続し、各ノードで前のノードで生成された結果を使用して関数を構築します。

出力は、パラメーターの値またはピクセルプロセッサーーノードの出力を定義します。

## グラフとの相違点

### ノード

Substance関数グラフで使用可能なノードは、Substanceグラフで発生するノードとは完全に異なります。 カタログ[こちら](../nodes-reference-for-fun/nodes-reference-for-function-graphs.md)をご覧ください。

### 出力

グラフとは異なり、関数には1つの出力しか含めることができません。

もう1つ注意すべき点は、最終的な結果を出力する特定のノードがないことです。 代わりに、期待する結果を生成するノードを出力として直接フラグ付けできます。

![Substance関数グラフの出力ノード](the-function-graph.resources/image2015-12-18-13-49-43.png "Substance関数グラフの出力ノード"){width="80%" align="center" zoomable="yes"}


#### 出力ノードの定義方法

出力を定義するには、必要な出力を生成するノードを右クリックし、*出力として設定ノード：*&#x200B;をクリックします

![出力ノードを定義しています](the-function-graph.resources/setoutputnode.gif "出力ノードを定義しています"){width="80%" align="center" zoomable="yes"}

>[!WARNING]
>
> **生成された結果の種類を再確認してください**
> 
> *出力ノードとして設定*&#x200B;が灰色表示されている場合は、ピクセルプロセッサーによって生成された値が、パラメーターまたはノードによって予期された値と異なっていることを示しています。

<table border="0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

グラフについては、別のグラフで作成された関数を読み込むことができます。 リファレンスグラフを右クリックして「リファレンスを開く」を選択すると、以下の操作を実行できます。

</td>
<td width="40%" style="border: 0;" valign="top">

![参照されたSubstance関数グラフを開く](the-function-graph.resources/image2017-6-27-10-44-55.png "参照されたSubstance関数グラフを開く"){zoomable="yes"}

</td>
</tr>
</table>

複数の関数を含むsbsがある場合は、それをSubstanceの関数グラフに直接ドラッグ&amp;ドロップして、表示されるリストからインポートする関数を選択できます。

![パッケージからSubstance関数グラフを削除](the-function-graph.resources/sbsdrag.gif "パッケージからSubstance関数グラフを削除"){width="80%" align="center" zoomable="yes"}
