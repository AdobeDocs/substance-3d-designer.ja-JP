---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/resources/bitmap-resource.html"
breadcrumb-title: ""
description: テクスチャベースのマテリアル作成のために、Substance 3D Designerでビットマップリソースを読み込み、作成、使用する方法について説明します。
helpx_creative_field: ""
helpx_description: Designer > Resources > Bitmap resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: ビットマップリソース
user-guide-description: ""
user-guide-title: ""
source-git-commit: 321f200d947104d22d1df19522750b4cb060bbf0
workflow-type: tm+mt
source-wordcount: '545'
ht-degree: 1%
---

# ビットマップリソース

ビットマップリソースは、[パッケージ](../../learning-tutorials/essentials/glossary/glossary.md#p)内のリソースです。

[ビットマップノード](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)を介したグラフで使用でき、[ベイカー](../../bakers/bakers.md)で入力として渡され、[3D ビュー](../../interface/3d-view/3d-view.md)でテクスチャとして直接適用されます。


## ストレージ

通常、ビットマップは、Designerが扱う最大のリソースです。 そのため、Designerでは2つの主要なファイルタイプでこれらのファイルを処理する方法を理解していると便利です。

### Substance 3Dファイル内(SBS)

SBSでのビットマップの保存方法は、[リンクするか読み込むか](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)によって異なります。最初に、この概念をよく理解してください。\
作成または読み込んだビットマップは、[ビットマップペイントツール](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)を使用して編集できます。

SVG(ベクターグラフィック)リソースとは異なり、ビットマップは常に外部に保存されます。
* **リンクされた**&#x200B;のビットマップは、ディスク上の現在の場所でインプレイス参照され、Designerはパッケージデータ内のその場所への参照を保持します。
* 新しいパッケージで&#x200B;**作成またはインポートされた**&#x200B;個のビットマップは、パッケージファイルがディスクに保存されるまで、一時的な場所に保持されます。 ディスクに保存されると、ビットマップはパッケージの横の`<package_name>.resources`フォルダーに保存されます。

### Substance 3Dアセット(SBSAR)

[SBSARファイル](../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)では、グラフの結果に関与しているビットマップがファイルに&#x200B;*埋め込まれています*。 これは、最終的なSBSARファイルサイズに大きな影響を与えることを意味します。

>[!TIP]
>
> この影響について詳しくは、「[ベストプラクティス](../../learning-tutorials/essentials/best-practices/best-practices.md)」セクションの[ファイル化の削減ガイドライン](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md)ページを参照してください。\
> このページでは、SBSARファイルに埋め込まれたビットマップのファイルサイズを最小限に抑えるための推奨事項を提供します。


## ファイルタイプ、カラーモード、解像度

多くのタイプの画像ファイルがサポートされていますが、ユースケースに最適なファイルを選択してください。\
関連する条件は次のとおりです。
* **圧縮：**&#x200B;可逆圧縮と非可逆圧縮、およびファイルサイズへの影響。
* **ビット深度:**&#x200B;滑らかなグラデーション、浮動小数点精度、HDRイメージのサポート。
* **カラーモード:** RGB、RGBA、グレースケール。


## 属性

パッケージ内のビットマップリソースには、カスタマイズ可能な属性が多数あります。\
ほとんどの属性には大きな目的がなく、ライブラリフィルター用ですが、少数の属性はファイルサイズに影響します。

| 名前 | 説明 |
| :-- | :-- |
| **識別子** | パッケージ内のビットマップリソースを参照するために使用される関数は、一意である必要があります。 |
| **ファイルパス** | リソースによって参照されるビットマップのディスク上のパスです。 |
| **説明** | このリソースの[エクスプローラー](../../interface/the-explorer-window/the-explorer-window.md)と[ライブラリ](../../interface/the-library/the-library.md)のツールヒントに表示された説明です。 |
| **カテゴリ** | [ライブラリ](../../interface/the-library/the-library.md)の[リソースの並べ替えとキュレーション](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)に使用されます。 |
| **ラベル** | [ライブラリ](../../interface/the-library/the-library.md)の[リソースの並べ替えとキュレーション](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)に使用されます。 |
| **作成者** | [ライブラリ](../../interface/the-library/the-library.md)の[リソースの並べ替えとキュレーション](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)に使用されます。 |
| **作成者URL** | [ライブラリ](../../interface/the-library/the-library.md)の[リソースの並べ替えとキュレーション](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)に使用されます。 |
| **タグ** | [ライブラリ](../../interface/the-library/the-library.md)の[リソースの並べ替えとキュレーション](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)に使用されます。 |
| **ユーザーデータ** | オプションの追加データ。ビットマップでは使用されません。 |
| **ライブラリに表示** | ビットマップを[ライブラリビューで非表示にするかどうかを決定します。](../../interface/the-library/the-library.md) |
| **ビットマップ形式** | RawまたはJpegは、SBSARファイルサイズに大きな影響を与えます。 詳しくは、[ファイル化の削減ガイドライン](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md)を参照してください。 |
| **ビットマップ圧縮品質** | Jpeg圧縮にのみ影響し、画質/ファイルサイズのバランスを決定します。 |


## PhotoshopファイルおよびIllustratorファイルのビットマップリソース

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![psd-filetype-icon.png](bitmap-resource.resources/psd-filetype-icon.png){width="64"}
![ai-filetype-icon.png](bitmap-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Adobe Photoshop(`.psd`)およびAdobe Illustrator(`.ai`)のファイルをDesignerに読み込むことができます。 これらのファイルに含まれているレイヤーとアートボードが抽出され、ビットマップリソースに変換されます。

詳しくは、専用ページを参照してください。
* [Photoshopファイルの読み込み](../psd-resource/psd-resource.md)
* [Illustratorファイルの読み込み](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
