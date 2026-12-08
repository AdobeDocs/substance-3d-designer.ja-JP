---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/interface/the-graph-view/graph-items/dot-node.html"
breadcrumb-title: ""
description: Substance 3D Designerのドットノードとポータルノードを使用して、接続ポイントを作成し、グラフフローを整理します。
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: ドットノード（ポータルも含む）
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '567'
ht-degree: 0%
---

# ドットノード（ポータルも含む）

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![グラフ項目：ドットノード（ポータルでもある）](../graph-items.resources/graphatomic_dot.png "グラフ項目：ドットノード（ポータルでもある）"){width="200"}

</td>
<td width="75%" style="border: 0;" valign="top">

**ドット**&#x200B;ノードは、接続の再ルーティングとグループ化によってグラフを簡素化およびクリーンアップできるヘルパーです。 この機能は、他のコネクションやノード上に長いコネクションが多数存在するグラフで特に便利です。

ドットノードのペアを&#x200B;**ポータル**&#x200B;として使用して、長距離を経由する接続を非表示にしたり、接続のルーティングが困難な場所で使用したりできます。

</td>
</tr>
</table>

## ドットノードの作成

ドットノードは、次のいずれかの方法で任意のグラフタイプに追加できます。

+++ リンク上に挿入

**Alt**&#x200B;キーを押しながら接続をポイントすると、ドットノードのプレビューが表示されます。次に、[LMB]をクリックすると、その場所の接続にドットノードが追加されます。

![ドットノードを挿入しています](dot-node.resources/dot-node-insert-optim.gif "ドットノードを挿入しています"){zoomable="yes" align="center"}

+++

+++ 節点コネクター

**Alt**&#x200B;キーを押しながら、ノードコネクターから新しいコネクションをドラッグして、その場所にドットノードを挿入します。

新しい接続を引き続きドラッグし、この操作を繰り返して、その接続を任意にルーティングできます。

![ドット：コネクターから作成](dot-node.resources/graph-dot_create-from-connector.gif "ドット：コネクターから作成"){width="80%" zoomable="yes" align="center"}

+++

+++ ノードメニュー

**スペースバー**&#x200B;を押して&#x200B;**ノードメニュー**&#x200B;を表示し、「ドット」の項目を選択するか、検索フィールドに`dot`と入力して、項目を表示して素早く検索します。

![ノードメニューのドットノード](dot-node.resources/dot-node-insert-menu.png "ノードメニューのドットノード"){width="80%" zoomable="yes" align="center"}

+++

>[!TIP]
>
> ドットノードが作成されると、その「名前」プロパティは自動的にフォーカスを取得するので、ノードの名前をすぐに編集できます。

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## リンクの結合

**Alt**&#x200B;を押しながら、ドットノードと同じソースからリンクされているリンク上にドットノードを移動して、結合します。

</td>
<td width="40%" style="border: 0;" valign="top">

![リンクを結合しています](dot-node.resources/dot-node-congrenate-links-optim.gif "リンクを結合しています"){zoomable="yes"}

</td>
</tr>
</table>

## ポータル

<table style="border: 0">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

![ポータルとしてのドットノード – アイコン](dot-node.resources/dot-node-portal.png "ポータルとしてのドットノード – アイコン")

</td>
<td width="85%" style="border: 0;" valign="top">

ドットノードを&#x200B;**ポータル**&#x200B;として使用すると、読みやすさを損なう面倒な長いリンクを設定することなく、グラフ内の長距離でデータを送信できます。 これにより、ドットノード間のリンクが効果的に非表示になります。

</td>
</tr>
</table>

![ポータルとしてのドットノード](dot-node.resources/dot-node-portal-demo.gif "ポータルとしてのドットノード"){width="80%" zoomable="yes" align="center"}

### ポータルの作成

送信機と受信機の2つのドット・ノード間には、送信機のドット・ノードに名前を付けると、ポータルが自動的に作成されます。 ドットノードに名前を付けるには、**Name**&#x200B;プロパティに一意の識別子を設定します。

グラフ内に1つ以上の名前付きドットノードがある場合、任意のドットノードを受信側として接続するには、次の手順を実行します。

* 受信機の入力と送信機の出力の間にリンクを作成すること。
* 受信機の&#x200B;**Input Portal**&#x200B;プロパティで送信機の名前を選択しています。

受信機を複製またはコピーすると、送信機との接続がポータルとして保持されます。

### ポータルの識別

ポータルとして使用されるドットノードには、ポータルとして使用されるコネクターの横に無線信号アイコンが配置される。

ポータルとして使用されている任意のドットノードを選択すると、他のポータルへの非表示の接続が破線で表示されます。

### ポータルの削除

送信機の&#x200B;**Name**&#x200B;がクリアされた場合、または非表示の接続が次の方法で削除された場合、ポータルは削除されます：

* ポータルを選択し、非表示の接続を選択して削除します。
* 受信機を選択し、プロパティの&#x200B;**入力ポータル**&#x200B;の横にある&#x200B;**X**&#x200B;ボタンを押します。

>[!IMPORTANT]
>
> [FX-Map グラフ](../../../../function-graphs/fxmaps/fxmaps.md)では、ドットノードをポータルとして使用できません。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### チュートリアル

ポータルとしてのドットノードに関する専用チュートリアルを作成しました。サムネールをクリックして、YouTubeで確認してください。

</td>
<td width="50%" style="border: 0;" valign="top">

[![dot-node-portal-tutorial.jpg](dot-node.resources/dot-node-portal-tutorial.jpg)](https://www.youtube.com/watch?v=n8ihB3YBRPo)

</td>
</tr>
</table>
