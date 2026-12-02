---
hold: true
title: Photoshopファイルの読み込み
description: Designer/リソース/Photoshopファイルの読み込み
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 0%
---

# Photoshopファイルの読み込み

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="psd-resource.resources/psd-filetype-icon.png" alt="Adobe Illustratorファイルアイコン">

</td>
<td width="85%" style="border: 0;" valign="top">

Designerでは、Adobe Photoshopファイル(`.psd`)のカンバスとレイヤーを[ビットマップリソース](../../resources/bitmap-resource/bitmap-resource.md)に抽出できます。

[レイヤー](https://helpx.adobe.com/jp/photoshop/desktop/create-manage-layers/get-started-layers/layers-overview.html)は、Photoshopファイル内のアートワークの個々のコンポーネントです。 各レイヤーは、個別のビットマップリソースに抽出されます。

</td>
</tr>
</table>


## レイヤーの読み込み

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

レイヤーの抽出は、次のいずれかの方法でトリガーできます。
* エクスプローラーのパッケージまたはフォルダーに`.psd`ファイルをドロップしています
* `.psd`ファイルをSubstance グラフにドロップしています
* エクスプローラーー内のパッケージまたはフォルダーのコンテキストメニューで&#x200B;**リンク/ビットマップ**&#x200B;アクションを使用する

**画像の選択**&#x200B;ダイアログが開き、ビットマップリソースに抽出するレイヤーを選択できます。\
Photoshopファイルの最上位の要素はカンバスで、アートワークは統合されています。 その他の項目は個々のレイヤーです。

「**フルフレーム**」オプションを使用すると、レイヤーの個別のバウンディングボックスではなく、カンバス全体の境界内にレイヤーを抽出できます。\
これは、カンバスの境界に達するレイヤーの相対的な位置を保持する場合に便利です。

>[!INFO]
> 
> レイヤーの抽出は、`psdparse`と呼ばれる専用ツールによって実行されます。 `.psd`ファイルを読み込むときに呼び出され、システム上の実行中のプロセスに一覧表示されます。

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-import-dialog.png" alt="「画像を選択」ダイアログでのレイヤーの抽出">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### レイヤーからビットマップリソース

ビットマップリソースは、専用のアイコンが付いた`.psd`ファイルに従って名前が付けられたフォルダーに作成され、Photoshopファイル内のレイヤーに従って名前が付けられます。

各ビットマップリソースは、対応するレイヤーの[ラスタライズ](../../learning-tutorials/essentials/glossary/glossary.md#r)であり、そのレイヤーの解像度で処理されます。 つまり、ベクトルとテキストはピクセルにレンダリングされます。\
これは、`.psd`ファイルの名前が付けられた統合キャンバスにも適用されます。

グラフで[ビットマップノード](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)としてビットマップリソースを使用する場合、ノードの&#x200B;**Resize mode**&#x200B;パラメーターを使用して、2の累乗解像度のテクスチャにレイヤーをマップする方法を制御できます。

ビットマップノードは、レイヤーに合う2のべき乗の最小の解像度で自動的に作成され、その&#x200B;**サイズ変更モード**&#x200B;パラメーターは、既定で`Stretch`に設定されています。

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-explorer.png" alt="「画像を選択」ダイアログでのレイヤー抽出">

</td>
</tr>
</table>

>[!NOTE]
> 
> Photoshopファイルで、システムにインストールされていない&#x200B;*fonts*&#x200B;が使用されている場合、レイヤーは見つからない字形でラスタライズされます。\
> そのような場合は、Photoshopでフォントをインストールするか、テキストをピクセルにラスタライズしてから読み込む必要があります。

### 識別子としてのレイヤーファイル

ビットマップリソースは、ラスタライズされたレイヤーをファイル名で参照します。 E.g. レイヤー`my_layer`は、パス`<psd_file_path>/my_layer.png`を持つビットマップリソースによって参照されています。

つまり、これらのリソースは通常のビットマップリソースと同じように動作し、`.psd`ファイル内のレイヤーを並べ替えても、対応するビットマップリソースとのリンクは解除されません。

Designerが`.psd`ファイルの変更を処理する方法について詳しくは、以下の[自動更新](#auto-refresh)のセクションを参照してください。


## 自動更新

ソース`.psd`ファイルを編集してPhotoshopに保存すると、そのレイヤーが自動的に再抽出され、対応するビットマップリソースが自動的に更新されます。

ただし、レイヤーの数や名前の変更は考慮されません。 より具体的には：
* ビットマップリソースの名前は、最初の読み込み時に設定され、レイヤー名が変更されても更新されません。
* レイヤーが削除されたか、名前が変更された場合、対応するビットマップリソースに`Linked file not found`警告が発生します。 リソースは手動で削除することもできます。
* 追加したレイヤーは自動的には読み込まれません。 `.psd`ファイルを再度読み込んで、新しいレイヤーをビットマップリソースに抽出できます。

## ライブラリ内のPhotoshopファイル

Photoshopファイルは、[ライブラリに追加](../../interface/preferences-window/project-settings/project-settings.md#library)された場所に存在し、ライブラリフィルターが[検出可能になるように設定](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)されている場合、Designerのライブラリに一覧表示できます。

プロジェクト設定で追加された場所の一覧の上にある&#x200B;**Photoshopドキュメントのレイヤーを表示**&#x200B;設定の場合も、Photoshopファイルのレイヤーが一覧表示されます。
