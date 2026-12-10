---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/resources/vector-graphics-svg-resource.html"
breadcrumb-title: ""
description: ベクターグラフィックをSubstance 3D Designerに読み込んでリソースとして使用し、プロシージャルのマテリアルを作成できます。
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: ベクターグラフィック（SVG）リソース
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '792'
ht-degree: 1%
---

# ベクターグラフィック（SVG）リソース

Substance 3D Designerは、SVGフォーマット（スケーラブルベクターグラフィック）を通じて、限られた種類と機能のベクターグラフィックセットをサポートしています。 SVGファイルは、外部リソースとして取り込むことも、Designerで直接作成することもできます。

読み込みまたは作成されると、それらのデータはパッケージデータに直接シリアル化されるので、外部ファイルは必要ありません。 その後、[ベクター編集ツール](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)を使用して2D ビューで編集できます。

ベクターグラフィックは、Substanceグラフでは[SVGノード](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)を介して使用できます。このノードは[それらをピクセルにラスタライズ](../../learning-tutorials/essentials/glossary/glossary.md#r)します。

>[!TIP]
>
> **Adobe Illustratorファイル** (`.ai`)をDesignerに読み込むことができます。以下の[Illustratorファイルのビットマップリソース](#bitmap-resources-from-illustrator-files)を参照してください。


## 属性

パッケージ内のSVGリソースには、カスタマイズ可能な属性が多数用意されています。 ほとんどのアトリビュートには大きな目的がなく、ライブラリフィルタ用ですが、レンダリング品質に影響を与えるものはほとんどありません。

| 属性名 | 目的 |
| :-- | :-- |
| **識別子** | パッケージ内のSVGリソースを参照するために使用されるリソースは、一意である必要があります。 |
| **ファイルパス** | リソースによって参照されるSVGファイルのディスク上のパスです。 |
| **説明** | このリソースの[エクスプローラー](../../interface/the-explorer-window/the-explorer-window.md)と[ライブラリ](../../interface/the-library/the-library.md)のツールヒントに表示された説明です。 |
| **カテゴリ** | [ライブラリ](../../interface/the-library/the-library.md)の[リソースの並べ替えとキュレーション](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)に使用されます。 |
| **ラベル** | [ライブラリ](../../interface/the-library/the-library.md)の[リソースの並べ替えとキュレーション](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)に使用されます。 |
| **作成者** | [ライブラリ](../../interface/the-library/the-library.md)の[リソースの並べ替えとキュレーション](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)に使用されます。 |
| **作成者URL** | [ライブラリ](../../interface/the-library/the-library.md)の[リソースの並べ替えとキュレーション](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)に使用されます。 |
| **タグ** | [ライブラリ](../../interface/the-library/the-library.md)の[リソースの並べ替えとキュレーション](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)に使用されます。 |
| **ユーザーデータ** | オプションの追加データ。ベクターグラフィックでは使用されません。 |
| **ライブラリに表示** | [ライブラリビュー](../../interface/the-library/the-library.md)でSVGリソースを非表示にするかどうかを指定します。 |
| **ベクターグラフィックの品質** | レンダリング品質に影響します。 範囲はリニアではなく、0.5で最高品質が達成されます。 |


## SVG作成

Designerではサポートされる機能が限られているため、使用する視覚機能に注意する必要があります。

一般に、次の条件が当てはまります。

* 単純なプリミティブシェイプとパスのみが正しく描画されることが保証されています
* ストロークはサポートされますが、結果として1ピクセル幅のストロークになるだけで、ストロークのスタイル設定は無視されます
* 破線スタイルは必ず壊れます
* レンダリングするには、テキストをパス/アウトラインに変換する必要があります
* 次の機能はサポートされていません。
  * [複合パス](https://helpx.adobe.com/ie/illustrator/desktop/manage-objects/reshape-transform-objects/create-compound-paths.html)
  * グラデーションなどの高度な機能
  * CSSプロパティのスタイル要素


## 推奨される書き出しオプション

書き出しオプションは、アプリケーションごとに少し異なります。

<table style="border: 0">
<tr style="border: 0">
<td width="70%" style="border: 0" valign="top">

### Adobe Illustrator

[Adobe Illustrator](https://www.adobe.com/jp/products/illustrator.html)では、以下のオプションに注意を払う場合、SVGの書き出しを最大限に制御できます。

* **名前を付けて保存**、*名前を付けて書き出し*&#x200B;は使用できません！
* **ストローク**&#x200B;は十分にサポートされていません。`Object > Path > Outline Stroke`を使用して確実に表示してください。
* **SVGプロファイル**&#x200B;は特に重要ではありませんが、`Tiny`プロファイルは間違いなく正しい設定をデフォルトとして使用します（通常）
* **フォント**:アウトラインに変換
* **CSSプロパティ：** &#39;スタイル要素&#39;以外のオプション&#x200B;**
* **Illustratorの編集機能を保持**：選択しない
* **レスポンシブ**：未確認

右側の図に、推奨される書き出しオプションを示します。

>[!IMPORTANT]
>
> アートボードは、生成されたSVGファイルの結果に影響を与える場合があります。 一部のIllustratorファイルテンプレートには、複数のアートボードが含まれています。\
> SVGとして保存する場合は、適切にトリミングされた1つのアートボードのみを用意し、アートボードウィンドウでそのアートボードを選択するようにしてください。

</td>
<td width="30%" style="border: 0" valign="top">

![Illustrator SVGの書き出しオプション](vector-graphics-svg-resource.resources/svg-export-options-ai.jpg "Illustrator SVGの書き出しオプション"){zoomable="yes" align="center"}
*クリックして拡大*

</td>
</tr>
</table>

### Inkscape

InkscapeはSVGとしてネイティブに保存されますが、ファイルフォーマットの制御は少なくなります。 Inkscapeファイルは主にアプリケーションでネイティブに動作しますが、いくつかの制限があります。

* Substance 3D Designerでは、線の幅は1 pxまでしか表示されません。**パス/パスの線**&#x200B;を使用して、動作させることができます。
* テキストは機能しません。テキストを機能させるには、**パス/パスのオブジェクト**&#x200B;を使用してください。

### Adobe Photoshop

PhotoshopのSVGエクスポーターが非常に限定されており(`File > Export > Export as..`)、現在Substance 3D Designerで正しい結果を生成できません。 シェイプとパスの情報を取得できますが、スタイルは常に要素として保存されます。これは互換性がありません。

単純な白黒のシェイプマスクに使用できます。解決策は、[Alphaの分割](../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md)を使用して、SVGからAlphaを取り出すことです。

または、Photoshopで書き出したSVGを[読み込み済み](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)にすることもできます。この場合、[アプリケーション内でスタイル情報をネイティブに編集](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)できます。

>[!TIP]
>
> **Photoshopファイル** (`.psd`)をDesignerに読み込み、読み込まれたレイヤーが抽出され、[ビットマップリソース](../bitmap-resource/bitmap-resource.md)に変換されます。\
> レイヤー内のベクターグラフィックはすべてラスタライズされます。
>
> 詳細については、専用ページを参照してください： [Photoshopファイルのインポート](../psd-resource/psd-resource.md)。



## Illustratorファイルのビットマップリソース

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ai-filetype-icon.png](vector-graphics-svg-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Adobe Illustrator (`.ai`)ファイルはDesignerに読み込むことができます。 これらのファイルに含まれるアートボードは、抽出、ラスタライズされ、ビットマップリソースに変換されます。

この方法では、すべての視覚的機能（グラデーション、ストローク、パターン、エフェクトなど）を維持したままアートボードをラスタライズします。 ベクトル情報を捨てるという犠牲を払って。

詳細については、専用ページを参照してください： [Illustratorファイルのインポート](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>
