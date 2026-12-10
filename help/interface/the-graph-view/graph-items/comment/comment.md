---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/interface/the-graph-view/graph-items/comment.html"
breadcrumb-title: ""
description: Substance 3D Designer グラフにコメントを付けて、ワークフローを文書化し、ノードの接続について説明します。
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Comment
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 注釈
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '351'
ht-degree: 1%
---

# 注釈

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![グラフ項目：コメント](../graph-items.resources/graphatomic_comment.png "グラフ項目：コメント"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

コメントとは、グラフ内の任意の場所に配置できる、自由に動くテキストのことです。

グラフの一部に注釈を付けたり、説明したりすることを目的としています。 その<b>Description</b>プロパティには、表示されているテキストが保持されています。

</td>
</tr>
</table>

>[!NOTE]
>
> コメントには、グラフ内のフットプリントを最小限に抑えることを目的とした自動改行が含まれています。

## コメントの作成

デフォルトのコメントの種類は、グラフの節点とは別に配置されます。

以下の方法で作成できます。

+++ ノードメニュー

グラフビューの&#x200B;**スペースバー**&#x200B;を押して&#x200B;**ノードメニュー**&#x200B;を開き、リストの「コメント」をクリックします。

検索フィールドに「`comment`」と入力すると、項目が表示され、より迅速に検索できます。

+++

+++ ショートカット

[環境設定](../../../../interface/preferences-window/preferences-window.md)の「コメント」項目にキーボードショートカットがマッピングされている場合は、グラフビューにフォーカスがあるときにそのショートカットを押します。

+++

+++ コンテキストメニュー

グラフビューで、任意のオブジェクトまたは空のスペースで&#x200B;**人民元**&#x200B;を押し、「**コメントを追加**」オプションを選択します。

+++

+++ グラフツールバー

グラフビューツールバーで、**ノードパレット**&#x200B;の[コメント]ボタンをクリックします。

+++

+++ ライブラリ

ライブラリで、**グラフ項目**&#x200B;を選択し、「コメント」項目をグラフビューにドラッグ&amp;ドロップします。

+++

>[!TIP]
>
> コメントを作成すると、その「説明」プロパティに自動的にフォーカスが移動し、コメントのテキストをすぐに編集できます。

## 親になったコメント

<table>
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

親の付いたコメントとは、ノードが移動したときにコメントが続き、グラフが削除されたときにコメントも一緒に削除されるように、ノードの特定のノード&#x200B;*に*&#x200B;添付されたコメントです。

*単一*&#x200B;ノードが現在選択されているとき、または単一ノードのコンテキストメニューを通じて作成されたコメントは、そのノードの親になります。

親のあるコメントにカーソルを合わせると、そのコメントがアタッチされているノードがハイライト表示されます。

</td>
<td width="30%" style="border: 0;" valign="top">

![コメント：親になったコメント](comment.resources/graph-comment_parented.gif "コメント：親になったコメント"){zoomable="yes"}

</td>
</tr>
</table>

## HTMLの書式設定

HTMLタグを使用してテキストを書式設定できます。 この書式設定は、コメントの<b>Description</b>プロパティの![](comment.resources/graph-frames_html-markup-button.png) <b>HTMLマークアップ</b>ボタンを使用して切り替えられます。

>[!TIP]
>
> この機能について詳しくは、[フレーム](../../../../interface/the-graph-view/graph-items/frame/frame.md)のドキュメントの<b>説明</b>セクションを参照してください。

![注釈：HTML注釈](comment.resources/graph-comment_html-markup.gif "注釈：HTML注釈"){zoomable="yes" align="center"}
