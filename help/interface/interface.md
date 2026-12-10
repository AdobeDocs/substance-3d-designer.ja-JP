---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/interface.html"
breadcrumb-title: ""
description: ビュー、パネル、カスタマイズオプションを含むSubstance 3D Designerワークスペースのインターフェイスについて説明します。
helpx_creative_field: ""
helpx_description: Designer > Workspace
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Workspace
user-guide-description: ""
user-guide-title: ""
source-git-commit: 68f4e265ed6bfff47965698b9cee1dfe444bc5b6
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 1%
---

# Workspace

ワークスペースは、<b>ドック</b>と呼ばれる個別の領域に分割されています。この領域は、Designerのメインウィンドウの[サイズを変更、移動、ドッキング解除](../interface/customizing-your-wor/customizing-your-workspace.md)して、フローティングドックにすることができます。

Designerの初期設定のドックのレイアウトは次のとおりです。

![Substance 3D Designerのメインウィンドウ](interface.resources/interface-main-window.jpg "Substance 3D Designerのメインウィンドウ")

>[!NOTE]
>
> Interface scaling
> 
> Designerは、特定の規模のユーザーインターフェイス要素&#x200B;*をOSから取得します*。 したがって、ユーザーインターフェイスの拡大・縮小に対する調整は、OSの表示設定で行う必要があります。
> 
> Windowsシステムの場合： Designerでディスプレイの設定が正しく適用されていることを確認するには、OSユーザーセッションの&#x200B;*ログアウト*&#x200B;し、これらの設定を変更した後で再度ログインします。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

## メインメニューとツールバー

メインツールバーからは、[環境設定ウィンドウ](../interface/preferences-window/preferences-window.md)などの追加のメニューにアクセスできます。また、新しいSubstance グラフやパッケージをすばやく作成するためのボタンも用意されています。

</td>
<td style="border: 0;" valign="top">

![メインメニューとツールバー](interface.resources/interface-main-toolbar.png "メインメニューとツールバー")

</td>
</tr>
</table>

* <b>ファイル： </b>新しいパッケージおよびリソースを作成したり、現在作業中のパッケージを保存して閉じたりすることができます。 このメニューの機能は、このツールバーのクイックボタンとしても使用できます。
* <b>編集： </b>取り消しとやり直しの機能（以下のクイックボタンとして使用できます）と、[環境設定](../interface/preferences-window/preferences-window.md)にアクセスして、深度内でカスタマイズすることができます。
* <b>ツール：</b> Substance engineを制御し、プラグインマネージャーにアクセスできるようにします。
* <b>ウィンドウ：</b>任意のウィンドウの表示と非表示を切り替えたり（一部のウィンドウは既定で非表示になります）、ウィンドウレイアウトを既定に戻すことができます。
* <b>ヘルプ： </b>SubstanceアカデミーやこのドキュメントWebサイトなど、その他の情報やオンラインリソースにアクセスできます。

## メインメニューとツールバー

![メインメニューとツールバー](interface.resources/interface-main-toolbar.png "メインメニューとツールバー")

メインツールバーは、[環境設定](../interface/preferences-window/preferences-window.md)などのいくつかの機能、設定、および情報のアクセスポイントです。

また、基本機能にいくつかのボタンが用意されています。
* 新しいグラフを作成
* パッケージの読み込み
* すべてのパッケージを保存
* ドロップダウン履歴スタックを使用した取り消しとやり直し

>[!NOTE]
>
>**macOS**&#x200B;で、メインメニューがmacOSのメニューバーに移動します。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## エクスプローラー

![エクスプローラー](interface.resources/interface-explorer.png "エクスプローラー"){zoomable="yes"}

エクスプローラーウィンドウは、[パッケージ](../before-you-start/overview/what-is-a-3d-file/what-is-a-substance-3d-file.md)とその[リソース](../resources/resources.md)を管理するための主要な手段です。 ここで、すべての作業セッションの開始と終了が行われます。

[詳細情報→](the-explorer-window/the-explorer-window.md)

</td>
<td width="50%" style="border: 0;" valign="top">

## ライブラリ

![ライブラリ](interface.resources/interface-library.png "ライブラリ"){zoomable="yes"}

ライブラリDockを使用すると、Designerのライブラリに含まれるすべてのコンテンツと[カスタムコンテンツ](../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)にデフォルトでアクセスできます。

[詳細情報→](the-library/the-library.md)

</td>
</tr>
</table>


## グラフビュー

グラフビュードックは、Substance 3D Designerで最も重要なウィンドウです。 Designerで利用できるあらゆる種類のグラフ（[Substanceグラフ](../compositing-graphs/substance-compositing-graphs.md)、[Substance関数グラフ](../function-graphs/function-graphs.md)、[FX-Mapグラフ](../function-graphs/fxmaps/fxmaps.md)）のノードネットワークが表示され、作成および編集できます。

[詳細情報→](the-graph-view/the-graph-view.md)

![グラフビュー](interface.resources/interface-graph-view.png "グラフビュー")

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## 2D ビュー

2D ビューは、ノードおよびビットマップリソースの出力を表示するためのビューポートです。 複数の表示モードと検査ツールが用意されています。

[詳細情報→](2d-view/2d-view.md)

![2D ビュー](interface.resources/interface-2d-view.png "2D ビュー"){zoomable="yes"}

</td>
<td width="50%" style="border: 0;" valign="top">

## 3D ビュー

3Dビューは、マテリアルをプレビューするための3D シーンのビジュアライゼーションを行い、異なる照明条件に合わせてスワップ可能です。 このパネルには、社内の3Dレンダラーが用意されています。

[詳細情報→](3d-view/3d-view.md)

![3D ビュー](interface.resources/interface-3d-view.png "3D ビュー"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

## プロパティ

プロパティドックは、コンテキストに応じた属性、調整可能なパラメーター、および生データのリストです。このリストで、エクスプローラー、グラフビュー、および3Dビュー全体のコンテンツのプロパティを確認および編集できます。

[詳細情報→](properties/properties.md)

</td>
<td width="30%" style="border: 0;" valign="top">

![プロパティ](interface.resources/interface-properties.png "プロパティ"){zoomable="yes"}

</td>
</tr>
</table>
