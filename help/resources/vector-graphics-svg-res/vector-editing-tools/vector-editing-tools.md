---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/resources/vector-graphics-svg-resource/vector-editing-tools.html"
breadcrumb-title: ""
description: Substance 3D Designerのベクター編集ツールを使用すると、プロシージャルのテクスチャ向けにSVGグラフィックを作成および編集できます。
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource > Vector editing tools
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: ベクター編集ツール
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1866'
ht-degree: 1%
---

# ベクター編集ツール

互換性のあるベクターグラフィックの[2D ビュー](https://docs.substance3d.com/display/SDDOC/2D+view)パネルで使用できる編集ツールについて説明します。


## 概要

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

[2D ビュー](https://docs.substance3d.com/display/SDDOC/2D+view)パネルには、基本的なベクター編集ツールが用意されており、[Substance 3D Designer](https://www.adobe.com/jp/products/substance3d-designer.html)内で直接&#x200B;*手動*&#x200B;でベクターグラフィックを作成または編集できます。 これらのツールは、例えば、*マスク*&#x200B;や&#x200B;*パターン*&#x200B;をすばやく作成する場合に特に便利です。

これらのツールは、ペン入力をサポートしています。 ペンディスプレイを利用するには、[2D ビュー](https://docs.substance3d.com/display/SDDOC/2D+view)パネルのドッキングを[解除](https://docs.substance3d.com/display/SDDOC/Customizing+your+workspace)し、配置して、ペイントに適した任意の構成にサイズ変更します。

編集内容は、[ヒストグラム](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Histogram)パネル、[タイル表示](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Viewport)、[背景画像](https://docs.substance3d.com/display/SDDOC/2D+view#id-2Dview-Backgroundimage)など、2D ビューパネルの他のすべての機能は、ベクター画像を編集している間も引き続き&#x200B;*使用*&#x200B;できます。*個別に元に戻す*

</td>
<td style="border: 0;" valign="top">

![](vector-editing-tools.resources/2dview-vectorediting-main.png){zoomable="yes"}

</td>
</tr>
</table>

>[!IMPORTANT]
>
> 編集できるのは、[新規またはインポート](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources)の[ベクターグラフィックリソース](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)のみです。

>[!TIP]
>
> **Adobe Illustrator**&#x200B;へのアクセス権を持つユーザーは、Illustratorでベクターグラフィックを作成し、Illustratorファイル(`.ai`)をDesignerに読み込んで、ファイルのアートボードをグラフで直接ラスタライズされたビットマップとして使用できます。
>
> 詳細については、専用ページを参照してください： [Illustratorファイルのインポート](../../ai-artboard-resource/ai-artboard-resource.md)


## ベクター編集ツールの有効化

ベクターグラフィック画像に関する次の基準が満たされると、[2D ビュー](https://docs.substance3d.com/display/SDDOC/2D+view)パネルでベクター編集ツールが自動的に有効になります。

* ベクターグラフィックイメージは[新規またはインポートされた](https://docs.substance3d.com/display/SDDOC/Importing%2C+Linking+and+New+Resources)リソースです
* ビットマップが[2D ビュー](https://docs.substance3d.com/display/SDDOC/2D+view)パネルに表示されます

*新しい* ベクターグラフィックイメージは、次の方法で作成できます：

* [エクスプローラー](https://docs.substance3d.com/display/SDDOC/The+Explorer+Window)パネルで、*SBSパッケージ*&#x200B;の人民元をクリックするか、パッケージ内の&#x200B;*フォルダー*&#x200B;をクリックしてコンテキストメニューを開き、**新規**&#x200B;サブメニューを開いて、「**SVG**」オプションを選択します
* [グラフ](https://docs.substance3d.com/display/SDDOC/The+Graph+view)で、[リソースノード](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)を作成し、コンテキストメニューの&#x200B;**新しいSVGから…**&#x200B;オプションを選択します

**新しいベクターデータ**&#x200B;のウィンドウが開き、新しいベクターグラフィックリソースの&#x200B;*名前*&#x200B;と&#x200B;*解決策*&#x200B;を設定できます。

>[!TIP]
>
> ベクター編集ツールで最高のパフォーマンスを得るには、解像度が&#x200B;*2の累乗*&#x200B;のベクターグラフィック画像（128、256、512、1024など）を使用することをお勧めします。

### 他のソフトウェアからのベクターグラフィックの書き出し

Designer *のみ*&#x200B;は、**SVG**&#x200B;ファイルフォーマットを使用するベクターグラフィックをサポートします。

Designerとその編集ツールの互換性と信頼性を最大限に高めるため、すべてのオブジェクトが&#x200B;*アウトライン*&#x200B;に変換され、*単色*&#x200B;を使用して&#x200B;*個別*&#x200B;のオブジェクトにグループ化が解除されていることを確認して、*以下が残らないようにしてください*:

* **テキスト**
* **グラデーション**
* **パターン** （塗りと線のアウトライン）
* **スタイル**

**Adobe Illustrator**&#x200B;のユーザーは、添付された画像を参照して、推奨されるSVG *書き出し設定*&#x200B;を利用できます。

+++ Adobe Illustrator書き出しオプション

![SVGのIllustrator書き出しオプション](vector-editing-tools.resources/demo-svg.png "SVGのIllustrator書き出しオプション"){width="80%" align="center" zoomable="true"}

+++

>[!NOTE]
>
> DesignerでのSVGの制限、他のソフトウェアからの書き出し、およびSVGのプロパティの詳細については、[ベクターグラフィック (SVG)リソース](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)を参照してください。


## ツール

ペイントツールとオプションは、[2D ビュー](https://docs.substance3d.com/display/SDDOC/2D+view)パネルの&#x200B;*ツールバー*&#x200B;に配置されています。 これらのツールバーは、*ハンドル*&#x200B;を&#x200B;**LMB**&#x200B;でクリックして押したままにすると、*パネルの任意の側*&#x200B;に再配置したり、*フローティングツールバー*&#x200B;として表示したりできます（3行で表示）。その後、目的の場所で&#x200B;**LMB**&#x200B;を離します。

ベクター編集ツールが有効になっている場合、2つのツールバーが表示されます。

* **ツールの選択** **ツールバー**: *ツールを選択*&#x200B;し、*塗りつぶし/アウトラインの色*&#x200B;を指定できます。既定では、2D ビューパネルの&#x200B;*左*&#x200B;側に配置されます
* **ツールオプションツールバー**: *現在選択されているツール*&#x200B;の&#x200B;*オプション*&#x200B;を設定できます。デフォルトでは、2D ビューパネルの&#x200B;*上*&#x200B;に配置されます

キーボードショートカットを使用するとツールにすばやくアクセスでき、ツール/関数名の後の括弧で囲まれた以下のマークが付きます。

+++ カラー選択

![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-primary.png)![](vector-editing-tools.resources/2dview-paintingtools-icon-colors-secondary.png) **カラー選択** *サムネイル*&#x200B;では、ベクターシェイプの&#x200B;*塗りつぶし*&#x200B;と&#x200B;*アウトライン*&#x200B;の色を定義できます。 次の方法で、各色の&#x200B;**カラーエディター**&#x200B;を開くことができます。

* **塗りつぶしの色：** *塗りつぶし*&#x200B;のカラーサムネール（上）をクリックするか、カンバス上のLMBをダブルクリックします

* **アウトラインの色：** *アウトライン*&#x200B;の色のサムネイル（下）をクリックするか、*Ctrl*&#x200B;を押しながらカンバス上のLMBをダブルクリックします

設定した色は、*現在選択されている図形*&#x200B;に適用されます。

現在の&#x200B;*アウトライン*&#x200B;の色が&#x200B;*黒*&#x200B;である場合(輝度 0またはRGB (0, 0, 0))、アウトラインの色の縮小表示を&#x200B;*クリック*&#x200B;するまで、選択した図形に&#x200B;*適用されません*&#x200B;が。

+++

+++ 変形

![変形ツール](vector-editing-tools.resources/2dview-vectorediting-transformation.png "変形ツール"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-transformation.png) **変形**&#x200B;ツール(V)で図形を選択し、その図形を変形ギズモに含めることができます。\
このギズモを使用すると、次の操作を実行できます。

| アクション | 説明 |
| :-- | :-- |
| **移動** | ギズモを&#x200B;*内側*&#x200B;でLMBを長押しします。 |
| **スケール** | ギズモに沿った&#x200B;*正方形のハンドル*&#x200B;のいずれかをクリックしてLMBを押したままにすると、オブジェクトが水平、垂直、またはその両方に&#x200B;*拡大・縮小*&#x200B;されます。 デフォルトでは、ギズモの&#x200B;*反対側*&#x200B;のハンドルに対して相対的に拡大/縮小が実行されます。 Altキーを押したままにすると、ギズモの&#x200B;*中心*&#x200B;に対して相対的にスケーリングされ、Shiftキーを押したままにすると、ギズモの幅/Height *比率*&#x200B;が&#x200B;*ロック*&#x200B;されます。 |
| **回転** | ギズモに沿った&#x200B;*正方形のハンドル*&#x200B;のいずれか、またはギズモの&#x200B;*外側*&#x200B;の横にあるLMBをクリックして押したままにします。 |

+++

+++ ノード

![ノードツール](vector-editing-tools.resources/2dview-vectorediting-node.png "ノードツール"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-node.png) **ノード**&#x200B;ツール(A)を使用すると、選択した図形の個々の頂点 （ノード）を選択し、その位置やハンドルを編集したり、頂点を追加または削除したりできます。 シェイプを選択すると、次のアクションを実行できます。

| アクション | 説明 |
| :-- | :-- |
| **頂点の追加** | シェイプのアウトライン上でCtrl + LMB |
| **頂点の削除** | 頂点のCtrl + LMB |
| **頂点の移動** | 頂点のLMBを押したままにする |
| **頂点ハンドルを移動する** | LMBのハンドルを押したままにします |
| **頂点ハンドルを個別に移動する** | ハンドルのAlt + LMBを押したままにします。 ハンドルは、*リセット*&#x200B;されるまで、このポイントを超えると&#x200B;*リンク解除*&#x200B;されます |
| **ハンドルのリセット** | 頂点でAlt+LMBをクリックします。 ハンドルが&#x200B;*頂点の位置*&#x200B;にリセットされます |
| **リセット頂点ハンドルを移動する** | 頂点のAlt+LMBを押したままにします。 *リンク*&#x200B;のハンドルが表示されます |

+++

+++ シェイプ

![シェイプツール](vector-editing-tools.resources/2dview-vectorediting-main.png "シェイプツール"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icons-shape.png) **シェイプ**&#x200B;ツール(M)は、現在の&#x200B;*塗りつぶし*&#x200B;カラーを使用したプリミティブなシェイプのセットを提供します。このカラーは、次のものから作成および編集できます。

* 長方形
* 楕円
* 角丸長方形：角丸の半径がロックされています。
* 多角形：八角形を作成します。

プリミティブを描画するには、*角*&#x200B;のいずれかのカンバス内の任意の場所でLMBを押したままにします。 Alt + LMBを押したままにして、*中心*&#x200B;から図形を描画します。

+++

+++ ペン

![ペンツール](vector-editing-tools.resources/2dview-vectorediting-pen.png "ペンツール"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-pen.png) **ペン**&#x200B;ツール(P)を使用すると、現在の&#x200B;*塗りつぶし*&#x200B;の色を使用して新しいユーザー設定の図形を描くことができます。 次の2つのモードを使用できます： **Path**&#x200B;および&#x200B;**フリーハンド**。

**パス**

シェイプは一度に1 頂点ずつ描画されます。 次のコントロールを使用できます。

| アクション | 説明 |
| :-- | :-- |
| **ストレートイン/ストレートアウトの頂点を追加** | LMBをクリック |
| **トーンカーブのイン/アウト頂点を追加** （調整された正接） | LMBを押したままドラッグ |
| **カーブイン/カーブアウト頂点を追加** （未調整正接） | LMBを押しながらドラッグし、次にAlt+LMBを押したままにする |
| **トーンカーブのイン/アウト頂点を追加** | トーンカーブのイン/アウト頂点（正接の位置が揃っていない場合）と同じですが、アウト線は&#x200B;*新しい頂点の上*&#x200B;に配置する必要があります。 |
| **直線のイン/アウト頂点を追加** | Alt+LMBを押しながらドラッグ |
| **次の頂点で図形を閉じる** | Ctrlキーを押したままにする |
| **現在の頂点の図形を閉じる** | Enterキーを押すか、現在の図形の&#x200B;*最初の頂点*&#x200B;で[LMB]をクリックします |

**フリーハンド**

LMBを押したままカンバス全体にペンをドラッグすると、シェイプを直接描画できます。

パスができるだけ近くなるように、頂点は線に沿って&#x200B;*自動的に配置*&#x200B;されます。 ストロークが終了すると、シェイプは&#x200B;*自動的に閉じる*&#x200B;になり、最初の頂点がストロークの最後に接続されます。

+++

+++ 押し出し

![押し出しツール](vector-editing-tools.resources/2dview-vectorediting-extrude.png "押し出しツール"){zoomable="yes"}

![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude.png) **押し出し**&#x200B;ツール(E) *では、*&#x200B;直径を設定&#x200B;*した形状を*&#x200B;合わせ、*描画モード*&#x200B;を使用してパスに沿って描画し、オプションツールバーで設定した&#x200B;*結合モード*&#x200B;に従ってキャンバスに結果を適用します。

次の描画モードを使用できます。

| 描画モード | 説明 |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-freeformpng.png) **フリーフォーム** | LMBを押しながら、カンバス上でペンをドラッグ&#x200B;*して、シェイプ*&#x200B;を直接描画します。<br>ストロークが終了すると、シェイプが一緒に追加されます。 |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-polygonal.png) **多角形** | LMBをクリックして角度を加えることで、図形&#x200B;*1面ずつ*&#x200B;描きます。<br>Enterキーを押すと、図形が一緒に追加されます。<br><br>描画された図形は、次のパラメーターを使用して制御できます：<ul><li><b>サイズ</b>:カーソル位置に描画される放射状シェイプの直径を制御します。</li><li><b>Smoothness</b>：ストロークの最後に一緒に追加したときの、描画されたシェイプの滑らかさ&#x200B;*および単純化*&#x200B;の量を制御します。</li></ul> |

描画が完了すると、次のいずれかの&#x200B;*結合モード*&#x200B;を使用して図形が追加され、現在選択されている図形と結合されます。

| 結合モード | 説明 |
| :-- | :-- |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-nomerge.png) **マージなし** | 図形は、選択した図形の&#x200B;*上*&#x200B;に&#x200B;*個別のオブジェクト*&#x200B;として描画されます。 |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-union.png) **組合** | 図形が選択した図形に&#x200B;*追加*&#x200B;されます。 |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-subtract.png) **減算** | 図形は選択した図形の&#x200B;*切り抜き*&#x200B;です。 |
| ![](vector-editing-tools.resources/2dview-vectorediting-icon-extrude-intersection.png) **交差点** | 新しい図形および選択した図形の&#x200B;*重なり合う*&#x200B;部分のみが残ります。 |

+++


## シェイプの操作

![図形の操作](vector-editing-tools.resources/2dview-vectorediting-shape-operations.png "図形の操作"){zoomable="yes"}

上記のツールに加えて、RMBをクリックすると表示されるコンテキストメニューを使用して、*選択した図形*&#x200B;に対して多くの操作を実行できます。 これらの操作には、キーボードショートカットが含まれています（以下の括弧内に示す）。これらの操作は、次のカテゴリに分類されています。

+++ シェイプの追加と削除

| アクション | ショートカット | 説明 |
| :-- | :-- | :-- |
| **選択範囲をコピー** | Ctrl + C | 選択した図形をクリップボードにコピーする |
| **選択範囲を切り取り** | Ctrl + X | 選択した図形をクリップボードにコピーし、図形を&#x200B;*削除*&#x200B;します |
| **貼り付け** | Ctrl + V | 現在クリップボードにある&#x200B;*カーソル位置*&#x200B;にコピーした図形を作成します |
| **貼り付け** | Ctrl + Shift + V | 現在クリップボードにある、*コピーした図形の場所*&#x200B;にコピーした図形を作成します |
| **選択範囲を削除** | 削除 | 選択した図形を削除します |

+++

+++ シェイプの配置

シェイプは&#x200B;*スタック*&#x200B;に配置されます。これは、カンバス内のシェイプの&#x200B;*順序*&#x200B;を設定します。つまり、上に配置されます。 新しい図形は、既定でキャンバスの&#x200B;*上*&#x200B;に作成されます。次のコントロールを使用すると、この配置を変更できます。

| アクション | ショートカット | 説明 |
| :-- | :-- | :-- |
| **前面へ移動** | ホーム | 選択した図形を&#x200B;*図形のスタックの*&#x200B;上&#x200B;*まで上げます* |
| **前面へ** | Page up | 選択した図形を図形のスタックで&#x200B;*上げる*&#x200B;に&#x200B;*1レベル* |
| **背面へ** | Page down | 選択した図形を図形のスタックで&#x200B;*下げる*&#x200B;図形を&#x200B;*1レベル*&#x200B;下げる |
| **返信** | 終了 | 選択した図形を図形スタックの&#x200B;*下*&#x200B;に&#x200B;*下*&#x200B;げます |

+++

+++ 新しいSVG画像に送信

現在の画像の図形を使用して、現在の[パッケージ](../../../before-you-start/overview/overview.md)に&#x200B;*新しい[SVGリソース](../../../resources/vector-graphics-svg-res/vector-graphics-svg-resource.md)*&#x200B;を作成できます。 この点に関して、以下のアクションが可能です。

| アクション | 説明 |
| :-- | :-- |
| **選択範囲を新しいSVGにコピー** | 新しいSVGリソースを作成し、選択した図形&#x200B;*をこの新しい画像にコピーします。* |
| **選択範囲を新しいSVGに切り取り** | 新しいSVGリソースを作成し、選択した図形&#x200B;*をこの新しい画像にコピー*&#x200B;して、*現在の画像*&#x200B;から削除&#x200B;*します。* |

+++
