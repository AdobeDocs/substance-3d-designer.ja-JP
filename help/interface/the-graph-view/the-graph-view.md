---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/interface/the-graph-view.html"
breadcrumb-title: ""
description: Substance 3D Designerのグラフビューを使用して、ノードベースのマテリアルグラフを作成および編集する方法について説明します。
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: グラフビュー
user-guide-description: ""
user-guide-title: ""
source-git-commit: a4c2e2345b8c0a83ad95ebf3a88dedb2867e878c
workflow-type: tm+mt
source-wordcount: '3778'
ht-degree: 0%
---

# グラフビュー

ここでは、Substance 3D Designerのグラフビュードックについて説明します。

グラフビューは、[Substance 3D Designer](https://www.adobe.com/jp/products/substance3d-designer.html)のメインウィンドウで、グラフの作成や編集を行います。 グラフビューには2つの主な領域があります。上部にあるツールバーは特定の機能にすばやくアクセスでき、実際のグラフ領域はノードが配置されます。

グラフビューは、すべての種類のグラフで使用されますが、[Substance グラフ](../../compositing-graphs/substance-compositing-graphs.md)、[関数グラフ](../../function-graphs/function-graphs.md)、[FX-Map グラフ](../../function-graphs/fxmaps/fxmaps.md)では、主にツールバー領域で少し異なります。

## ビューポート移動

グラフは、次の操作を使用してナビゲートできます。

+++ パン

<b>MMB/Ctrl + RMB</b>を使用してグラフビューをパンします。 トラックパッド（macOSのみ）、<b>2本指でスワイプ</b>します。

![グラフビューのパン](the-graph-view.resources/navigating-pan.gif "グラフビューのパン"){width="512px"}

+++

+++ ズーム

<b>MouseWheel / Alt + RMB</b>を使用して、グラフビューのカーソルの位置にズームします。 トラックパッド（macOSのみ）で、<b>Cmd</b>を押しながら2本指ピンチ/2本指スワイプを使用します。

![グラフビューの拡大表示](the-graph-view.resources/navigating-zoom.gif "グラフビューの拡大表示"){width="512px"}

>[!NOTE]
>
> ズーム方向
> 
> 各ズーム方法は、他の方法と反転する：
> 
> * マウスホイールを&#x200B;*上げるとグラフビューが近づく*
> * Alt+RMBを押しながらグラフビューを上へ&#x200B;*プッシュ*&#x200B;します
> 
> ズーム方向は、[環境設定](../../interface/preferences-window/preferences-window.md)で反転できます。

+++

+++ 焦点

<b>Fキー</b>を使用して、選択されたグラフにフォーカスするか、何も選択されていない場合はノード全体にフォーカスします。
リンクは無視されます。フレームではノードのみが考慮されます。

![グラフビューに焦点を合わせる](the-graph-view.resources/navigating-focus.gif "グラフビューに焦点を合わせる"){width="512px"}

+++

+++ ナビゲーションピン

<b>F2キー</b>を使用して<b>ナビゲーションピン </b>を使用すると、グラフの主要な部分にジャンプできます。 [.](../../interface/the-graph-view/graph-items/graph-items.md)の下の[グラフ項目](#graph-items)を参照

![グラフビューでナビゲーションピンを使用する](the-graph-view.resources/navigating-pins.gif "グラフビューでナビゲーションピンを使用する"){width="512px" zoomable="yes"}

+++

## オブジェクトの移動

オブジェクト（ノードまたはグラフ項目）のLMBをクリックし、カーソルを押したままドラッグしてグラフの周りの<b>ノードを移動</b>します。 複数のオブジェクトが選択されている場合は、選択されているすべてのオブジェクトがカーソルの下のオブジェクトと一緒に移動します。

オブジェクトの移動中にカーソル<b>がグラフビューの境界線</b>に達すると、カーソルの方向にビューがパンされます。 カーソルが境界からさらに離れるほど、パンが速くなることに注意してください。\
これは、グラフビューの境界線をまたいで選択範囲ボックスを描画する場合にも当てはまります。

既定では、オブジェクトは移動時に<b>グリッドにスナップ</b>されます。 Ctrlキー(Windows)または⌘キー(macOS)を押しながらオブジェクトを移動すると、そのスナップが無効になります。

## グラフ項目

グラフの整理や移動に役立つヘルパーオブジェクトがいくつか用意されています。特に、複雑なノードのネットワークが増え、読みにくくなったとき、このオブジェクトが役立ちます。

* <b>ドットノード</b>では、接続のルート変更と結合が可能で、<b>ポータル</b>として使用して、長い接続または扱いにくい接続を非表示にすることができます。
* <b>フレーム</b>を使用すると、目に見えるタイトルと色分けされたノードをグループ化できます。
* <b>コメント</b>を使用すると、ノードまたはノードのグループの目的を追跡し、その他の役立つ注釈を追加できます。
* <b>ナビゲーションピン</b>を使用すると、グラフの目標点にすばやくジャンプできます。

>[!NOTE]
>
> 詳細については、このドキュメントの[グラフ項目](../../interface/the-graph-view/graph-items/graph-items.md)を参照してください。

## グラフコンテキストメニュー

グラフの空き領域で「RMB」をクリックすると、コンテキストメニューが表示され、次のオプションを選択できます。

| Option | 説明 |
|---|---|
| **ノードの追加** | ノードメニューを開き、グラフにノードを追加します。 |
| **コメントを追加** | 親のない[Comment](../../interface/the-graph-view/graph-items/graph-items.md) グラフオブジェクトを追加します。 |
| **フレームの追加** | [フレーム](../../interface/the-graph-view/graph-items/graph-items.md)グラフオブジェクトを追加します。 |
| **ピンの追加** | [ピン](../../interface/the-graph-view/graph-items/graph-items.md)グラフオブジェクトを追加します。 |
| **ドットノードの追加** | [ドット](../../interface/the-graph-view/graph-items/graph-items.md)ノードを追加します。 |
| **3Dビューで出力を表示する** | 使用状況を一致させることで、グラフのすべての出力を[3Dビュー](../../interface/3d-view/3d-view.md)のマテリアルに割り当てます。 以下の[3Dビューとの対話](#interacting-with-the-3d-view)を参照してください。 |
| **3Dビューで出力をリセットして表示する** | [3Dビュー](../../interface/3d-view/3d-view.md)のマテリアルをリセットし、使用状況に合わせてすべてのグラフの出力をそのマテリアルに割り当てます。 以下の[3Dビューとの対話](#interacting-with-the-3d-view)を参照してください。 |
| **2D ビューの出力を表示する** | [2D ビュー](../../interface/2d-view/2d-view.md)のグラフの出力の1つを表示します。 以下の[2D ビューの操作](#interacting-with-the-2d-view)を参照してください。 |
| **ノードサムネイルの計算** | [画像キャッシュ](../../interface/preferences-window/preferences-window.md)に保存されるグラフ内のすべてのノードの結果の計算をトリガーし、最初の出力をサムネイルとして使用します。 |
| **ノードのサムネールを消去する** | グラフ内のすべてのノードの結果を含む[画像キャッシュ](../../interface/preferences-window/preferences-window.md)をクリアします。これにより、ノードのサムネールがクリアされます。 |
| **パッケージの保存** | このグラフを含むパッケージを保存します。 |
| **貼り付け** | 現在クリップボードにコピーされているノード（上流接続を含む）をカーソルの位置に貼り付けます。 カーソルがグラフビュー ビューポートにない場合、節点はビューポートの中心に配置されます。 |
| **リンクなしで貼り付け** | 現在クリップボードにコピーされているノード（アップストリーム接続を除く）をカーソルの位置に貼り付けます。 カーソルがグラフビュー ビューポートにない場合、節点はビューポートの中心に配置されます。 |
| **すべて選択** | グラフ内のすべてのノードを選択します。 |
| **前のピン** | グラフ内の前の[ピン](../../interface/the-graph-view/graph-items/graph-items.md)オブジェクトに移動します。 |
| **次のピン** | グラフ内の次の[ピン](../../interface/the-graph-view/graph-items/graph-items.md)オブジェクトに移動します。 |
| **選択範囲をコピー** | 選択したノード、接続、およびパラメータ値をクリップボードにコピーします。 |
| **選択範囲を削除** | 選択したノードを削除します。 |
| **削除して再リンク** | 選択したノードを削除し、可能であればアップストリームノードからダウンストリームノードに直接接続して置き換えます。 |
| **選択範囲を複製** | 選択したノードを、上流のコネクションを含めて同じグラフのカーソル位置に複製します。 カーソルがグラフビュー ビューポートにない場合、節点はビューポートの中心に配置されます。 |
| **リンクのない選択範囲を複製** | 上流のコネクションを除いて、選択したノードを同じグラフのカーソル位置に複製します。 カーソルがグラフビュー ビューポートにない場合、節点はビューポートの中心に配置されます。 |
| **上位ノードの選択** | 選択したノードの上位にあるすべてのノードを選択します。 |
| **ダウンストリームノードの選択** | 選択したノードの下流にあるすべてのノードを選択します。 |
| **リンクの入れ替え** | 選択した入力デバイスと出力コネクターのペアの接続を入れ替えます。<br><br>選択に2つのリンクが含まれているか、2つのノードが同じ3番目のノードの入力に接続されている3つのノードが含まれている場合にのみ使用できます。 |
| **ノード/選択を無効にする** | 選択したノードを無効にして、ストリームの結果に影響を与えないようにします。 以下の&#x200B;**ノードを無効にする**&#x200B;を参照してください。 |

## ノードの操作

グラフは主に、データを取り込み、生成し、変更して、グラフの結果として出力できるノードの容器です。 ノードを使用するには、次の概念とアクションが必要です。

### ノードの作成と管理

グラフの種類に関係なく、次の5つの方法でグラフにノードを配置できます。

+++ ノードツールバーから

<b>ノードツールバー</b>のアイコンをクリックまたはドラッグします。 [アトミックノード](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)のみをこのように配置できます。

![ツールバーからアトミックノードを作成する](the-graph-view.resources/node-creation-toolbar.gif "ツールバーからアトミックノードを作成する"){width="512px" zoomable="yes"}

+++

+++ ノードの追加アクション

ノードの空の領域を右クリックし、<b>グラフを追加</b>を選択します。 [アトミックノード](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)のみをこのように配置できます。

![グラフを右クリックしてアトミックノードを作成する](the-graph-view.resources/node-creation-rightclick.gif "グラフを右クリックしてアトミックノードを作成する"){width="512px" zoomable="yes"}

+++

+++ ライブラリから

<b>ライブラリビュー</b>からグラフビューに縮小版をドラッグします。 このメソッドは、ノードインスタンス[&#128279;](../../compositing-graphs/nodes-reference-for-com/node-library/node-library.md)を含むすべての種類のノードに対して機能します。

![ライブラリからノードを作成しています](the-graph-view.resources/node-creation-library.gif "ライブラリからノードを作成しています"){width="512px" zoomable="yes"}

+++

+++ ノードメニュー

<b>スペースバー</b>を押して、<b>ノードメニュー</b>にアクセスします。

![スペースバーメニューを使用したノードの作成](the-graph-view.resources/node-creation-spacebar.gif "スペースバーメニューを使用したノードの作成"){width="512px" zoomable="yes"}

+++

+++ キーボードショートカット

ノードにマップされた<b>キーボードショートカット</b>を使用します。 マッピングは[環境設定ウィンドウ](../../interface/preferences-window/preferences-window.md)で実行されます。

グラフビュー内のカーソルの位置に節点が作成されます。\
カーソルがビューポートの外にある場合、ノードはビューポートの中心に作成されます。

![キーボードショートカットを使用したノードの作成](the-graph-view.resources/node-creation-shortcuts.gif "キーボードショートカットを使用したノードの作成"){width="512px"}

+++

別のノードを選択したときにノードが配置された場合、Designerは新しいノードを古いノードに自動的に接続しようとします。\
この自動接続により、古いノードの&#x200B;*後*&#x200B;の新しいノードが常にフローに配置されます。

ノードの削除は、失われたリンクの処理方法に応じて、次の2つの方法で行うことができます。

+++ 削除

ノードを選択して<b>Delete</b>を押すか、右クリックして<b>Delete selection</b>を選択します。 これにより、既存のすべての接続が切断され、機能が失われる可能性があります。

![ノードを削除しています](the-graph-view.resources/node-deletion-delete.gif "ノードを削除しています"){width="512px"}

+++

+++ 削除して再リンク

ノードを選択して<b>Backspace</b>を押すか、右クリックして<b>削除して再リンク</b>を選択します。 これにより、可能な場合はリンクを維持し、機能が損なわれないようにします。

![ノードの削除と再リンク](the-graph-view.resources/node-deletion-backspace.gif "ノードの削除と再リンク"){width="512px" zoomable="yes"}

+++

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

### ノードメニュー

ノードの<b>スペースバー</b>を押すと、グラフビューメニューが表示されます。

このメニューを使用すると、検索インターフェイスを介して[ライブラリ](../../interface/the-library/the-library.md)内のすべてのノードにアクセスでき、お気に入りのノードを使用して一覧の一番上に表示できます。

矢印キーを使用して検索結果を確認できます。 リスト&#x200B;*ループ*&#x200B;で、最初のアイテムで上向き矢印キーを使用すると最後のアイテムに移動します。

検索は&#x200B;*ファジー*&#x200B;です。つまり、検索語に小さな違いがあることは認められます。 例：「カラー」と「カラー」、「ノーマライズ」と「ノーマライズ」など

グラフで&#x200B;*single*&#x200B;ノードが選択されている場合、またはノードメニューをドラッグしてノードコネクターを生成した場合、検索結果は出力の種類に基づいて自動的に&#x200B;*フィルター*&#x200B;されます。\
たとえば、種類がグレースケールの[プライマリ入力](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)を持つノードのみが、種類がグレースケールの出力に対して一覧表示されます。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![グラフビュー:ノードメニュー](the-graph-view.resources/graph-node-menu_fuzzy-search.png "グラフビュー:ノードメニュー")

</td>
</tr>
</table>

### ノードの選択

1つまたは複数のノードを選択して、コピー、削除、グラフ上での移動などを行うことができます。

*単一*&#x200B;ノードを選択するには、ノード上にカーソルを置き、[LMB]をクリックします。

*複数*&#x200B;ノードを選択するには、次の方法を使用できます：

+++ 1つずつ

![ノードを1つずつ選択](the-graph-view.resources/node-selection-onebyone.gif "ノードを1つずつ選択"){width="512px"}

<b>Ctrl</b>を押したまま、ノードの<b>LMB</b>をクリックします。 選択されていないノードは選択範囲に&#x200B;*追加*&#x200B;されますが、選択されたノードは選択範囲から&#x200B;*削除*&#x200B;されます。

+++

+++ 選択ボックス

グラフの空き領域で<b>LMB</b>をクリックし、カーソルを&#x200B;*押したままドラッグ*&#x200B;して、選択ボックスを描きます。 LMBを離すときに、ボックス内のノード&#x200B;*少なくとも部分的に含まれる*&#x200B;が選択されます。

![選択ボックスを使用してノードを選択する](the-graph-view.resources/node-selection-box.gif "選択ボックスを使用してノードを選択する"){width="512px" zoomable="yes"}

+++

+++ 上流 

ノードの<b>RMB</b>をクリックし、<b>上位ノードの選択</b>オプションを選択します。ノードと、ノードの&#x200B;*入力*&#x200B;に接続されているストリームの一部であるすべてのノードが選択されます。

![上位ノードを選択しています](the-graph-view.resources/node-selection-upstream.gif "上位ノードを選択しています"){width="512px" zoomable="yes"}

+++

+++ 下流

ノードの<b>RMB</b>をクリックし、<b>ダウンストリームノードの選択</b>オプションを選択します。ノードと、ノードの&#x200B;*出力*&#x200B;に接続されているストリームの一部であるすべてのノードが選択されます。

![ダウンストリームノードを選択しています](the-graph-view.resources/node-selection-downstream.gif "ダウンストリームノードを選択しています"){width="512px" zoomable="yes"}

+++

### ノードコンテキストメニュー

ノード上のRMBをクリックすると、コンテキストメニューが表示され、次のオプションを含めることができます。

| Option | 説明 |
|---|---|
| **2D ビューの出力を表示する** | [2D ビュー](../../interface/2d-view/2d-view.md)のノードの出力の1つを表示します。 以下の[2D ビューの操作](#interacting-with-the-2d-view)を参照してください。 |
| **3Dビューで表示** | 使用状況を一致させることで、ノードのすべての出力を[3D ビュー](../../interface/3d-view/3d-view.md)のマテリアルに割り当てます。 以下の[3Dビューとの対話](#interacting-with-the-3d-view)を参照してください。 |
| **リセットして3Dビューで表示** | [3Dビュー](../../interface/3d-view/3d-view.md)のマテリアルをリセットし、使用状況を一致させることで、そのノードのすべての出力をそのマテリアルに割り当てます。 以下の[3Dビューとの対話](#interacting-with-the-3d-view)を参照してください。 |
| **3Dビューで出力を表示する** | 用途を一致させることで、[3Dビュー](../../interface/3d-view/3d-view.md)のマテリアルに特定のノード出力を割り当てます。<br><br>[グラフインスタンス](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)ノードで使用可能です。 |
| **コメントを追加** | [Comment](../../interface/the-graph-view/graph-items/graph-items.md) グラフオブジェクトを作成し、このノードの親にします。 |
| **フレームの追加** | [フレーム](../../interface/the-graph-view/graph-items/graph-items.md) グラフオブジェクトを作成し、選択したノードに合わせます。 |
| **情報をクリップボードにコピー** | ノードの一意の識別子(UID)をクリップボードにコピーします。 |
| **パラメーターの表示** | このノードの[ノードパラメーターの表示](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)ダイアログを表示します。 |
| **作成** | このノードの入力および/または出力ごとに入力および/または出力ノードを作成します。<br><br>[グラフインスタンス](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)ノードで使用可能です。 |
| **参照を開く** | このノード[&#128279;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)によって参照されているグラフ を別のグラフビュータブとして読み込みます。<br><br>[グラフインスタンス](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)ノードで使用可能です。 |
| **コンテキスト内の参照を開く** | 現在のグラフのコンテキストで、このグラフで参照されている[ノード](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)を既存のグラフビュータブのブレッドクラムとして読み込みます。<br><br>[環境設定](../../interface/preferences-window/preferences-window.md)で「**コンテキスト内編集を有効にする**」がオンになっている場合は、[グラフインスタンス](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)ノードで使用できます。 |
| **選択範囲からグラフを作成** | 選択したノードを新しいグラフにコピーします。 |
| **選択範囲をコピー** | 選択したノード、接続、およびパラメータ値をクリップボードにコピーします。 |
| **選択範囲を削除** | 選択したノードを削除します。 |
| **削除して再リンク** | 選択したノードを削除し、可能であればアップストリームノードからダウンストリームノードに直接接続して置き換えます。 |
| **選択範囲を複製** | 選択したノードをアップストリームコネクションを含めて同じグラフに複製します。 |
| **リンクのない選択範囲を複製** | 選択したノードを同じグラフに複製します（アップストリームコネクションを除く）。 |
| **上位ノードの選択** | 選択したノードの上位にあるすべてのノードを選択します。 |
| **ダウンストリームノードの選択** | 選択したノードの下流にあるすべてのノードを選択します。 |
| **リンクの入れ替え** | 選択した入力デバイスと出力コネクターのペアの接続を入れ替えます。<br><br>選択範囲に2つのリンクが含まれている場合に使用できます。 |
| **ノード/選択を無効にする** | ノードまたは選択したノードを無効にして、ストリームの結果に影響を与えないようにします。 以下の&#x200B;**ノードを無効にする**&#x200B;を参照してください。 |

>[!IMPORTANT]
>
> カーソルを&#x200B;*ノード上*&#x200B;に置いたときに&#x200B;*RMB*&#x200B;がクリックされた場合、現在グラフ内で他のノードが&#x200B;*選択*&#x200B;されているかどうかに関係なく、これらのコンテキストメニューオプションのいくつかが&#x200B;*その*&#x200B;ノードを対象とします。
> 
> したがって、予測可能な結果を得るには、コンテキストメニューのアクションを使用して、実際にターゲットにする選択の一部であるノードにカーソルを常に配置することをお勧めします。

### ノードの接続

ノードAの&#x200B;*出力コネクター*&#x200B;は、別のノードBの&#x200B;*入力ノード*&#x200B;に接続できます。これにより、コネクター Bは、計算を実行するためにAによって出力されたデータを使用することになります。

>[!NOTE]
>
> ノードのすべてのコネクターが接続されている必要はありません&#x200B;**。 コネクターを公開したままにすると、次のような結果になります。
> 
> * *input*&#x200B;ノードの場合： コネクターは、その入力に対して設定された既定値に戻ります。
> * *output* グラフの場合：コネクターが計算されるときにデータは無視され、破棄されます。

*任意の順番*&#x200B;で、各コネクターの[LMB]をクリックすると、<b>新しいリンクを作成</b>できます。

![ノードの接続](the-graph-view.resources/links-create.gif "ノードの接続"){width="512px" zoomable="yes"}

また、ノードAが選択されている状態でノードBが作成された場合、ノードAの&#x200B;*最初の出力*&#x200B;はノードBの&#x200B;*プライマリ入力*&#x200B;に自動的に接続されます。

![プライマリ入力への自動接続](the-graph-view.resources/links-primaryinput.gif "プライマリ入力への自動接続"){width="512px" zoomable="yes"}

次の操作は、*既存*&#x200B;リンクで実行できます：

+++ 削除

リンクを削除するには、リンクの<b>LMB</b>をクリックして&#x200B;*削除*<b>、</b>を押すか、リンクがある接続をAltキーを押しながらクリックします。 Altキーを押しながらクリックすると、その接続上のすべてのリンクが削除されます。

![リンクを削除しています](the-graph-view.resources/links-delete.gif "リンクを削除しています"){width="512px"}

+++

+++ 複製

リンクを複製するには、<b>Ctrl</b>を押しながら、カーソルの<b>LMB</b>をクリックして、コネクターをドラッグします。 別のコネクターで「LMB」をクリックしてリンクを接続します。

![リンクを複製しています](the-graph-view.resources/links-duplicate.gif "リンクを複製しています"){width="512px"}

+++

+++ 移動

<b>Shift</b>を押しながら、カーソルの<b>LMB</b>をクリックしてコネクターをドラッグすることで、コネクター間でリンクを選択して移動できます。 別のコネクターーで<b>LMB</b>をクリックして、リンクを接続します。

![リンクの移動](the-graph-view.resources/links-move.gif "リンクの移動"){width="512px"}

+++

### ノードの無効化

>[!NOTE]
>
> これは、[グラフ](../../compositing-graphs/substance-compositing-graphs.md)にのみ適用されます。

ノードを無効にして、グラフに&#x200B;*効果なし*&#x200B;にすることができますが、切断したり削除したりする必要はありません。

無効になっているノードの動作は次のとおりです。

* サムネイルの代わりに、![](the-graph-view.resources/graph-badge-disabled.png) <b>無効</b>バッジ、*破線の輪郭*、内部&#x200B;*再ルーティング*&#x200B;リンクと共に表示されます。
* ノードは、*メイン入力*&#x200B;で受信したデータを出力します。
* 無効なノードは&#x200B;*チェーン*&#x200B;できます。
* プロパティと接続は&#x200B;*変更されていません*;
* 無効な状態は&#x200B;*保存*&#x200B;されており、セッション間で維持されます。
* SBSARに公開する場合、結果のファイルはノードの無効な状態を&#x200B;*考慮*&#x200B;します。つまり、表示されたものが取得されます。

<b>Shift + D</b>のキーストロークを使用するか、ノードを右クリックしてコンテキストメニューの<b>Disable node/Disable selection</b>をクリックすると、選択したグラフのノードまたはグループを無効にできます。

![ノードを無効にしています](the-graph-view.resources/node-disabling.gif "ノードを無効にしています"){width="512px"}

>[!IMPORTANT]
>
> 次の条件に一致するノードのみを無効にできます：
> 
> * ノードには少なくとも&#x200B;*1つの入力*&#x200B;があります
> * ノードには&#x200B;*1つの出力*&#x200B;しかありません
> * メイン入力と出力の&#x200B;*型*&#x200B;は&#x200B;*一致*&#x200B;する必要があります（グレースケールからグレースケール、色から色など）
> * 選択したすべてのノードの状態が&#x200B;*同じである*&#x200B;必要があります。つまり、すべてのノードを有効にする必要があり、有効にする場合も同じルールが適用されます

## 2D ビューとのやり取り

>[!NOTE]
>
> これは、[グラフ](../../compositing-graphs/substance-compositing-graphs.md)にのみ適用されます。

[2D ビュー](../../interface/2d-view/2d-view.md)でノードの出力を表示するには、ノードでLMBをダブルクリックするか、ノードでRMBをクリックし、コンテキストメニューの[2D ビューの出力を表示](#interacting-with-the-2d-view)をクリックします。 ノードに複数の出力がある場合は、サブメニューから目的の出力を選択します。

[グラフビュー](https://substance3d.adobe.com/)の何もない領域でRMBをクリックし、コンテキストメニューの[[2D ビューの出力を表示]](#interacting-with-the-2d-view)をクリックすると、2D ビュー内の任意のグラフ出力を表示できます。 グラフに複数の出力がある場合は、サブメニューから目的の出力を選択します。

## 3Dビューの操作

>[!NOTE]
>
> これは、[グラフ](../../compositing-graphs/substance-compositing-graphs.md)にのみ適用されます。

[3Dビュー](../../interface/3d-view/3d-view.md)でノード出力を適用するには、ノードのRMBをクリックし、コンテキストメニューの<b>3Dビューで表示</b>オプションを選択します。 ノードに複数の出力がある場合は、サブメニューから目的の出力を選択します。 次に、3Dビューで現在使用されているシェーダーのターゲットチャンネルを選択します。

（*[グラフ](../../compositing-graphs/substance-compositing-graphs.md)のみ*） グラフビューの何もない領域で「人民元」をクリックし、コンテキストメニューの「<b>3Dビューで出力を表示</b>」オプションを選択すると、3Dビューのすべてのグラフ出力を適用できます。 グラフに1つ以上の[Output](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)ノードが存在し、[正しく設定](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)されていることを確認してください。

## ツールバー

>[!NOTE]
>
> 完全な一覧は、[グラフ](../../compositing-graphs/substance-compositing-graphs.md)にのみ適用されます。 他の種類のグラフには、これらのオプションの&#x200B;*制限されたセット*&#x200B;があります。

### グラフツール

メインツールバーは、すべてのグラフタイプに含まれており、一般的な機能を提供するとともに、他のツールバーを表示するかどうかを切り替えることができます。 次の関数が用意されています。

![](the-graph-view.resources/graphtools-focusselection.png) **フォーカスの選択** (F)\
選択範囲にフォーカスが表示されます。選択範囲が空の場合は、シーン全体がフォーカスされます。

![](the-graph-view.resources/graphtools-resetzoom.png) **ズームのリセット** (Z)\
現在のズームレベルをデフォルトの状態に戻し、ビューをグラフの中央に配置します。 ズームインまたはズームアウトです。

![](the-graph-view.resources/graphtools-exportview.png) **グラフビューのエクスポート**\
</b>グラフ全体を1:1の解像度でイメージとしてエクスポートします。 グラフ全体のスクリーンショットを共有する場合に便利です。

![](the-graph-view.resources/graphtools-nodeinfo.png) **ノード情報**\
*- コネクター名の表示：*&#x200B;ノード上の各コネクターの名前の表示を切り替えます。\
*– ノードバッジの表示：*&#x200B;すべてのノードのノードバッジを切り替えます。\
*– ノードサイズの表示：*&#x200B;ノード解像度の表示を切り替えます（[グラフ](../../compositing-graphs/substance-compositing-graphs.md)のみ）。\
*– 表示タイミング：*&#x200B;各ノードのミリ秒のタイミングの表示を切り替えます（[Substance グラフ](../../compositing-graphs/substance-compositing-graphs.md)のみ）。\
*– ズームアウト時にテキストの拡大を制限する：* [グラフ項目](../../interface/the-graph-view/graph-items/graph-items.md)のテキストを、ズームしきい値を超えて一定の画面サイズに維持します。これにより、ズームアウト時にテキストが明瞭に表示されます。

![](the-graph-view.resources/image2020-6-26-16-26-52.png) **ノードファインダー** (Ctrl+F)\
グラフ内のノード、表示されるパラメーター、その他の変数を検索できます。 詳細については、[専用ページ](../../interface/the-graph-view/node-finder/node-finder.md)を参照してください。

![](the-graph-view.resources/graphtools-highlightflow.png) **フローの強調表示**\
現在選択されているノードの前または後に接続されているノードをハイライト表示します。 ノードの複雑なパスをトレースするのに適しています。

![](the-graph-view.resources/graphtools-nodepalette.png) **ノードパレット**\
ノードツールバーの表示/非表示を切り替えます。以下を参照してください。

![](the-graph-view.resources/graphtools-rectanglelinks.png) **長方形のリンク**\
ノード間の丸みを帯びたリンクまたは長方形のリンクを切り替えます。 [FX-Maps.](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)では使用できません

![](the-graph-view.resources/graphtools-nodealignment.png) **ノードアラインメントツール**\
選択したノードをグラフに配置します。 詳細については、[専用ページ](../../interface/the-graph-view/node-alignment-tools/node-alignment-tools.md)を参照してください。

#### グラフのみ

![](the-graph-view.resources/graphtools-parentsize.png) **親ページサイズ**\
親解像度コントロール設定の表示を切り替えます。以下を参照してください。

![](the-graph-view.resources/graphtools-linkmodes.png) **リンク作成モード** (1、2、3)\
標準(1)、マテリアル(2)、コンパクトノード(3)のいずれかのリンク作成モードを選択して、マテリアル コネクターを個別にまたはバッチでリンクします。 詳細については、[専用ページ](../../interface/the-graph-view/link-creation-modes/link-creation-modes.md)を参照してください。

![](the-graph-view.resources/graphtools-timing.png) **タイミング制御**\
すべてのノードをリセットし、すべてのタイミングをリセットできます。

![](the-graph-view.resources/graph-cleaner.jpg) **ツール**\
*– クリーン：* [Output](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)ノードに接続されていないストリームの一部であるすべてのノードを削除します。\
*– エクスポート出力：* [ビットマップエクスポートインターフェイス](../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md)を開きます。\
*– 出力の再エクスポート：*&#x200B;前のエクスポート操作を再実行します。\
*- PSD エクスポーター:* [PSD エクスポーター](../../compositing-graphs/exporting-psd-files/exporting-psd-files.md)インターフェイスを開きます。

![](the-graph-view.resources/graphtools-cache.png) **ノードイメージキャッシュ**\
</b>ノードイメージキャッシュの表示を切り替えます。以下を参照してください。

![](the-graph-view.resources/graph-cleaner.jpg) **未使用のノードを削除する**\
</b>グラフの未使用ノードを削除するためのオプションを表示します。以下を参照してください。

### ノードパレット

グラフの種類によって、ノードツールバーは異なります。

[![ノードパレット](the-graph-view.resources/graphtools-nodepalette-substance.png)](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)<br>
<b>[グラフ](../../compositing-graphs/substance-compositing-graphs.md):</b> [アトミックノード](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)および[グラフ項目](../../interface/the-graph-view/graph-items/graph-items.md)を参照してください。


![グラフ項目パレット](the-graph-view.resources/graphtools-nodepalette-function.png "グラフ項目パレット")<br>
<b>[Substance関数グラフ](../../function-graphs/function-graphs.md):</b> [グラフ項目](../../interface/the-graph-view/graph-items/graph-items.md)を参照してください。


![FX-Mapパレット](the-graph-view.resources/graphtools-nodepalette-fxmap.png "FX-Mapパレット")<br>
<b>[FX-Map グラフ](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md):</b> [グラフ項目](../../interface/the-graph-view/graph-items/graph-items.md)を参照してください。

### 親ページサイズ

![親サイズツールバー](the-graph-view.resources/graphtools-parentsize.png "親サイズツールバー")

このツールバーは[Substance グラフ](../../compositing-graphs/substance-compositing-graphs.md)でのみ使用でき、グラフの&#x200B;*親*&#x200B;の[出力サイズ](../../compositing-graphs/output-size/output-size.md)を設定します。これは、*親に相対的* [継承方式](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)を使用する場合のグラフの出力サイズに影響します。

水平方向および垂直方向のサイズはデフォルトでリンクされていますが、非正方形テクスチャの場合は&#x200B;*リンク解除*&#x200B;できます。 また、デフォルト値の256 x 256にリセットすることもできます。

### ノードイメージキャッシュ

![ノードイメージキャッシュの設定](the-graph-view.resources/graph-toolbar-node-cache.png "ノードイメージキャッシュの設定")

[Substance グラフ](../../compositing-graphs/substance-compositing-graphs.md)のノードを計算するときにキャッシュの使用を切り替えます。

ノードが計算されると、出力イメージはメモリ（キャッシュ）に保存されます。このため、このノードが変更の影響を受けない場合は、グラフの再計算時に&#x200B;*再利用*&#x200B;できます。 つまり、実際に変化するグラフの一部だけが再計算されます。

このキャッシュのメモリ記憶域の制限は、<b>メモリ</b>セクションの[環境設定](../../interface/preferences-window/preferences-window.md)の<b>一般</b>セクションで変更できます。

このオプションを有効にすると、計算の全体的な応答性が大幅に向上しますが、Designerのメモリ使用量が大幅に増加します。

### 未使用ノードを削除

![使用されていないノードの削除ドロップダウンメニュー](the-graph-view.resources/graph-cleaner-menu.jpg "使用されていないノードの削除ドロップダウンメニュー")

グラフを繰り返して試してみると、最終的な結果に影響を与えない一部のノードが取り残される可能性があります。 これにより、グラフレンダリングの最初の段階ですべてのノードが評価されるため、乱雑で無駄な計算が加わります。

![](the-graph-view.resources/graph-cleaner.jpg)未使用のノードを削除</b>ツールは、*出力*&#x200B;ノードで終了するストリームの&#x200B;*部分ではなく*&#x200B;部分のすべてのノードを削除します。 唯一の例外は&#x200B;*input*&#x200B;ノードです。これを削除すると、このグラフを参照する[インスタンス化](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)のインターフェイスが変わるためです。

![使用されていないノードを削除する](the-graph-view.resources/graph-cleaner.gif "使用されていないノードを削除する")

最初のオプションでは、*現在* グラフに対してクリーニングが排他的に適用されます。

現在のグラフが[Substance グラフ](../../compositing-graphs/substance-compositing-graphs.md)の場合、2番目のオプションが有効になり、*すべてのノードパラメーター関数*&#x200B;をクリーンアッププロセスに含めることができます。 つまり、nodeパラメーター値を制御する[関数グラフ](../../function-graphs/function-graphs.md)に未使用のノードがある場合、そのグラフも同じ規則に従ってクリーンアップされます。

クリーニングが完了すると、レポートダイアログが表示されます。 `GraphCleaner`にタグ付けされたログの詳細については、<b>コンソール</b>で確認できます。 これらのログには、グラフおよびパラメーター関数ごとに削除されたノードの数が含まれます。

影響を受けるすべてのグラフで、*単一*&#x200B;の操作でクリーンアップを元に戻すことができます。
