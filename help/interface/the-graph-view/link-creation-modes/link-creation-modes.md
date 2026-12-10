---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/interface/the-graph-view/link-creation-modes.html"
breadcrumb-title: ""
description: ノードを効率的に接続するためのSubstance 3D Designer グラフビューのリンク作成モードについて説明します。
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Link creation modes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: リンク作成モード
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4bc8119f74d46907451904f1824a73608cec762c
workflow-type: tm+mt
source-wordcount: '424'
ht-degree: 0%
---

# リンク作成モード

グラフでは、次の3つのモードのいずれかを使用してノードを接続できます。

<table style="table-layout:fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![リンク作成モード：標準](link-creation-modes.resources/link-creation-mode-standard.gif "リンク作成モード：標準"){zoomable="yes"}\
*クリックして拡大*

</td>
<td style="border: 0;" valign="top">

![リンクの作成モード： マテリアル](link-creation-modes.resources/link-creation-mode-material.gif "リンクの作成モード： マテリアル"){zoomable="yes"}\
*クリックして拡大*

</td>
<td style="border: 0;" valign="top">

![リンクの作成モード：コンパクトマテリアル](link-creation-modes.resources/link-creation-mode-compact-material.gif "リンクの作成モード：コンパクトマテリアル"){zoomable="yes"}\
*クリックして拡大*

</td>
</tr>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-standard.png) **標準** (1)

条件は適用されません。

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-material.png) **マテリアル** (2)

入力と出力は、それらの使用状況に基づいて照合されます。

2つのうちどちらか一方のみが使用されている場合、接続は標準モードと同様に実行されます。

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-compact.png) **コンパクトマテリアル** (3)

マテリアルと同じです。

同じ&#x200B;*グループ*&#x200B;に属する入力と出力が折りたたまれています。

</td>
</tr>
</table>

![](link-creation-modes.resources/link-creation-mode.png) **リンク作成モード**&#x200B;ボタンをクリックするか、上記のキーボードショートカットを使用して、グラフツールバーでいつでもモードを切り替えることができます。

**マテリアル**&#x200B;および&#x200B;**コンパクトマテリアル**&#x200B;モードでは、*用途が一致しない*&#x200B;入力と出力の間の接続は禁止されています。

## モード

|                 | ![link-creation-mode-icon-standard.png](link-creation-modes.resources/link-creation-mode-icon-standard.png)<br>標準 | ![link-creation-mode-icon-マテリアル.png](link-creation-modes.resources/link-creation-mode-icon-material.png)<br>マテリアル | ![link-creation-mode-icon-compact.png](link-creation-modes.resources/link-creation-mode-icon-compact.png)<br>コンパクトなマテリアル |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **入力** | すべての入力が表示されます。 | すべての入力が表示されます | 1つのグループにつき1入力のみ |
| **出力** | すべての出力が表示されます。 | すべての出力が表示されます | グループあたり1つの出力のみ |
| **リンク** | すべてのリンクが表示されます。 | すべてのリンクが表示されます | 1つのグループにつき1つのリンクのみ（緑） |
| **接続** | リンクは1つずつ接続します。 | リンクは、一致する使用状況に基づいて複数リンクのマテリアルグループとして接続します。<br>一方の端に使用法が存在する場合、接続は標準です。 | リンクを1つのリンクの接続グループとしてマテリアルします。 |

{style="table-layout:fixed"}

## グループの割り当て

<table>
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

**マテリアル**&#x200B;および&#x200B;**コンパクトマテリアル**&#x200B;モードを使用するには、グラフの&#x200B;**入力**&#x200B;および&#x200B;**出力**&#x200B;ノードにグループを割り当てる必要があります。

ノードの&#x200B;**Attributes**&#x200B;パラメーターでグループを割り当てるには、**Group**&#x200B;プロパティにグループ名を入力します。 グループには任意の文字列値を指定できます。また、大文字と小文字を区別して&#x200B;*まったく同じ*&#x200B;のグループ名を共有する場合、リンクはグループ化されます。

グラフを参照するグラフインスタンス上で&#x200B;*暗いカプセルで囲む*&#x200B;ことにより、ノードのグループ化された入力および出力が視覚的に示されます。

</td>
<td width="25%" style="border: 0;" valign="top">

![ノードのグループカプセル](link-creation-modes.resources/link-creation-mode-group-node.png "ノードのグループカプセル"){zoomable="yes"}

</td>
</tr>
</table>

![グループ属性](link-creation-modes.resources/link-creation-mode-group.png "グループ属性"){zoomable="yes" align="center"}\
*クリックして拡大*

## 使用状況と一致するリンク

リンクをグループ化したら、個々の入力を出力と一致させる必要があります。 これは、**Input**&#x200B;および&#x200B;**Output**&#x200B;ノードの&#x200B;**Usage**&#x200B;属性によって実行されます。 入力と出力の両方の&#x200B;*使用法が*&#x200B;に一致すると、リンクが作成されます。 一致する使用法が見つからない場合、リンクは作成されません。

![Usage属性](link-creation-modes.resources/link-creation-mode-usage.png "Usage属性"){zoomable="yes" align="center"}\
*クリックして拡大*
