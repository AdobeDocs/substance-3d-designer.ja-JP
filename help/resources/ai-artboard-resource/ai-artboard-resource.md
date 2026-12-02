---
hold: true
title: Illustratorファイルの読み込み
description: Designer/リソース/Illustratorファイルの読み込み
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '604'
ht-degree: 0%
---

# Illustratorファイルの読み込み

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="ai-artboard-resource.resources/ai-filetype-icon.png" alt="Adobe Illustratorファイルアイコン">

</td>
<td width="85%" style="border: 0;" valign="top">

Designerでは、Adobe Illustratorファイル(`.ai`)のアートボードを[ビットマップリソース](../../resources/bitmap-resource/bitmap-resource.md)に抽出できます。

[アートボード](https://helpx.adobe.com/jp/illustrator/desktop/create-manage-artboards/add-edit-artboards/introduction-to-artboards.html)は、Illustratorファイル内の個々のカンバスです。 各アートボードは、個別のビットマップリソースに抽出されます。

</td>
</tr>
</table>

>[!NOTE]
>
> この機能はLinuxでは利用できません。\
> そのプラットフォームでは、`.ai`個のファイルが汎用リソースとして読み込まれ、アートボードを参照する既存のパッケージは、`Linked file not found`の警告を発生させるビットマップリソースを含んだ読み込みを行います。

## アートボードのインポート

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

アートボードの抽出は、次のいずれかの方法でトリガーできます。
* エクスプローラーのパッケージまたはフォルダーに`.ai`ファイルをドロップしています
* `.ai`ファイルをSubstance グラフにドロップしています
* エクスプローラーー内のパッケージまたはフォルダーのコンテキストメニューで&#x200B;**リンク/Illustratorファイル**&#x200B;アクションを使用する

**画像を選択**&#x200B;ダイアログが開き、ビットマップリソースに抽出するアートボードを選択できます。

>[!INFO]
> 
> アートボードの抽出は、`aiserver`と呼ばれる専用ツールによって実行されます。 セッションで初めて`.ai`ファイルを読み込むときに呼び出され、システム上の実行中のプロセスに一覧表示されます。

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-import-dialog.png" alt="「画像を選択」ダイアログでのアートボード抽出">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### アートボードからビットマップリソース

ビットマップリソースは、`.ai`ファイルの名前と専用のアイコンが付いたフォルダーに作成され、Illustratorファイルのアートボードの名前が付けられます。

各ビットマップリソースは、対応するアートボードの[ラスタライズ](../../learning-tutorials/essentials/glossary/glossary.md#r)であり、そのアートボードの解像度を使用します。 すなわち、ベクトルはピクセルにレンダリングされます。

グラフのリソースを[ビットマップノード](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)として使用する場合は、ノードの&#x200B;**Resize mode**&#x200B;パラメーターを使用して、アートボードを2の累乗解像度でテクスチャにマップする方法を制御できます。

ビットマップノードは、アートボードに収まる最小2のべき乗の解像度で自動的に作成され、その&#x200B;**サイズ変更モード**&#x200B;パラメーターはデフォルトで`Stretch`に設定されています。

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-explorer.png" alt="「画像を選択」ダイアログでのアートボード抽出">

</td>
</tr>
</table>

>[!NOTE]
> 
> Illustratorファイルで、システムにインストールされていない&#x200B;*fonts*&#x200B;が使用されている場合、アートボードは見つからない字形でラスタライズされます。\
> そのような場合は、Illustratorでフォントをインストールするか、テキストをアウトラインに変換してから読み込む必要がある場合があります。

### 識別子としてのインデックス

ビットマップリソースは、インデックスで`.ai`ファイル内のアートボードを指しています。\
これは、次の2つの意味を持ちます。
* Illustratorファイルでアートボードの名前を変更しても、Designerのビットマップリソースの名前は変更されません。
* `.ai`ファイルのアートボードの並べ替えや削除を行うと、ビットマップリソースが異なるアートボードを指すことになり、ビットマップリソース名は変更されないため混乱が生じる可能性があります。

Designerが`.ai`ファイルの変更を処理する方法について詳しくは、以下の[自動更新](#auto-refresh)のセクションを参照してください。

## 自動更新

ソース`.ai`ファイルを編集してIllustratorに保存すると、そのアートボードが自動的に再抽出され、対応するビットマップリソースが自動的に更新されます。

ただし、アートボードの数や名前の変更は考慮されません。 より具体的には：
* ビットマップリソースの名前は最初の読み込み時に設定され、アートボード名が変更されても更新されません。
* アートボードを削除すると、対応するビットマップリソースに`Linked file not found`警告が発生します。 リソースは手動で削除することもできます。
* 追加されたアートボードは、自動的には読み込まれません。 `.ai`ファイルを再読み込みして、新しいアートボードをビットマップリソースに抽出できます。

## ライブラリ内のIllustratorファイル

Illustratorファイルは、[ライブラリに追加](../../interface/preferences-window/project-settings/project-settings.md#library)された場所に存在し、ライブラリフィルターが[検出可能になるように設定](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)されている場合、Designerのライブラリに一覧表示できます。

プロジェクト設定で追加された場所の一覧の上にある&#x200B;**「Photoshopドキュメントのレイヤーを表示」**&#x200B;設定の場合も、Illustratorファイルのアートボードが一覧表示されます。
