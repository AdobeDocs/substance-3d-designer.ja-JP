---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/substance-compositing-graphs/exporting-bitmaps.html"
breadcrumb-title: ""
description: Substance合成グラフからテクスチャとビットマップを書き出し、外部のアプリケーションやワークフローで使用する方法について説明します。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exporting Bitmaps
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: ビットマップの書き出し
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 2%
---

# ビットマップの書き出し

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

このページでは、Substance 3D Designerで様々なビットマップファイル形式に書き出す方法と、複数のUVタイルを一括して書き出す方法について説明します。[PSDファイルに書き出し](../exporting-psd-files/exporting-psd-files.md)する場合は、専用のページが別途用意されています。

</td>
<td width="70%" style="border: 0;" valign="top">

![簡易化された文書の書き出し](exporting-bitmaps.resources/exportflow.png "簡易化された文書の書き出し")

</td>
</tr>
</table>


## 概念のエクスポート

ビットマップを書き出すときは、次の点に注意してください。

* パッケージではなく、**グラフからエクスポート**&#x200B;します。 パッケージは画像コンテンツだけを生成するわけではありません。
* 書き出されるビットマップの数（および解像度）は、グラフの&#x200B;**出力**&#x200B;によって決まります。
* すべての出力/ビットマップに対してファイルタイプが設定されています。
* 書き出しは[公開](../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)とは異なります。違いをよく理解してください。

## 「出力の書き出し」ダイアログの表示

書き出しの準備ができたら、書き出しダイアログにアクセスする方法は2つあります。

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

[エクスプローラー](../../interface/the-explorer-window/the-explorer-window.md)ウィンドウで、書き出すグラフを右クリックし、**[出力をビットマップとして書き出し]**&#x200B;を選択します

![](exporting-bitmaps.resources/export-explorer.gif){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

[グラフビュー](../../interface/the-graph-view/the-graph-view.md)で、[ツール]ボタン![](exporting-bitmaps.resources/tools-button.png)をクリックし、**[出力のエクスポート…]**&#x200B;を選択します

![](exporting-bitmaps.resources/export-graph.gif){zoomable="yes"}

</td>
</tr>
</table>

## テクスチャを書き出し

「出力を書き出し」ダイアログがデフォルトで「テクスチャ」タブに開き、グラフが出力したテクスチャを書き出すことができます。
書き出しをカスタマイズするオプションが表示されます。

1. **保存先：**&#x200B;すべてのファイルの保存先です。
2. **形式：**&#x200B;書き出されたすべてのファイルに使用されるファイルの種類。
3. **パターン：**&#x200B;メタデータのキーワードに基づいてファイルの種類を生成する一般的なメソッドです。 検証のために、最初の出力に基づくファイル名の例を以下に示します。\
   以下に、使用可能なすべてのオプションを示します。
   * `$(graph)` – 現在のグラフの名前
   * `$(identifier)` – 現在の出力の識別子
   * `$(description)` – 現在の出力の説明
   * `$(label)` – 現在出力のラベル
   * `$(user\_data)` – 現在の出力のカスタムユーザーデータ
   * `$(group)` – 現在の出力の出力グループ
   * `$(colorspace)` – 現在の出力のカラースペース（*OCIO*&#x200B;および&#x200B;*Adobe ACE* [カラーマネジメント](../../color-management/color-management.md)モードでのみ使用可能）
4. **出力：** グラフの特定の出力および出力グループのオンとオフを切り替えます。 ボタンを使用して、すべてのオンとオフを切り替えることができます。 1つのビットマップのみが変更されている場合に便利です。
5. **自動書き出し：**&#x200B;切り替えボタンを使用すると、変更が行われるとすぐに、グラフ出力を自動的に再書き出しできます。 現在のグラフのみ。 設定によっては重い場合や遅い場合があります。
6. **書き出し：**&#x200B;現在の設定で書き出すか、ダイアログを閉じます。

![出力ダイアログのエクスポート](exporting-bitmaps.resources/fromgraph-1.png "出力ダイアログのエクスポート"){align="center"}

>[!INFO]
> 
> テクスチャはグラフで計算された解像度で書き出されます。多くの場合、この解像度はグラフの親解像度を継承します。 グラフで画像の解像度がどのように計算されるかについて詳しくは、[出力サイズ](../../compositing-graphs/output-size/output-size.md)のページに移動してください。

## バッチテクスチャ

DesignerでUVタイルメッシュを操作する場合は、書き出しダイアログを少し異なる方法で使用して、複数のUVタイルを一度にバッチ書き出しすることができます。 このワークフローを理解し、[グラフ](../../compositing-graphs/substance-compositing-graphs.md)を1つ以上のUVタイルに適切に割り当てていることを確認してください。\
「バッチ」タブを使用すると、作業中（親）の解像度とは異なる解像度でグラフをすばやく書き出すことができます。

エクスプローラー&#x200B;*の[UVタイルに割り当てられたグラフ]を右クリック*&#x200B;するか、[ツール]ボタンを使用してグラフビューの&#x200B;*UVタイルに割り当てられたグラフ*&#x200B;を開いて、上記と同じ方法でダイアログを開始します。

1. **バッチテクスチャ:**&#x200B;標準の[**テクスチャ**]タブの代わりにこのタブを選択してください。選択しない場合、オプション2 ～ 3は使用できません。
2. **UV タイル:**&#x200B;出力と同様に、特定のUV タイルの書き出しのオンとオフを切り替えることができます。
3. **[出力サイズ](../../compositing-graphs/output-size/output-size.md):**&#x200B;書き出し解像度を上書きします。これにより、最大サイズで書き出しながら、より小さく、より効率的に作業できます。

![バッチ書き出し出力ダイアログ](exporting-bitmaps.resources/batch.png "バッチ書き出し出力ダイアログ"){align="center"}

## MaterialX

[専用ページ](../export-materialx/export-materialx.md)に移動して、グラフ出力を[MaterialX](../../learning-tutorials/essentials/glossary/glossary.md#m)に書き出す方法を確認してください。
