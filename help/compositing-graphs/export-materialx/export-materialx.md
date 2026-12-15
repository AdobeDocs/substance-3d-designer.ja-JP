---
title: MaterialX への書き出し
description: Designer/Substance合成グラフ/マテリアルXに書き出し
source-git-commit: 6f3e9950e0e1c167d959d40cd07d9994c03c0f8a
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 1%
---

# MaterialX への書き出し


<table style="border: 0;">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Designerでは、Substanceグラフの出力をMaterialXファイルに書き出すことができます。

MaterialXは、3Dレンダラーがシェーディングに使用する、ポータブルで交換可能なフォーマットで、サーフェスまたはボリュームの外観を記述するための規格です。\
外観は、展開可能なノードの標準ライブラリを持つグラフによって定義されます。

[XML](../../learning-tutorials/essentials/glossary/glossary.md#x)形式を使用しており、Autodesk Maya、Pixar RenderMan、NVIDIA Omniverseなど、多くのアプリケーションやレンダラーでサポートされています。

詳細： [公式サイト](https://materialx.org/)

</td>
<td width="25%" style="border: 0;" valign="top">

![MaterialXロゴ](export-materialx.resources/materialx-logo.png){width="256"}

</td>
</tr>
</table>


## MaterialXへのエクスポート方法

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

MaterialXへの書き出しは、[出力の書き出し](../exporting-bitmaps/exporting-bitmaps.md#displaying-the-export-outputs-dialog)ダイアログから実行されます。\
「`MaterialX`」タブには、エクスプローラー内の専用のアクションから直接アクセスできます。

選択したグラフ出力は、次の要件の&#x200B;*すべて*&#x200B;を満たしている場合、書き出されたMaterialXファイルに含まれます。

1. 出力が有効になります
2. 出力はグラフ内のノードに接続されます
3. 出力には、ターゲットマテリアル定義に含まれている定義済みの使用法が少なくとも1つあります
4. 出力は、ターゲットマテリアル定義での使用でサポートされている型の値を提供します

これらの要件を満たしていない有効な出力に対しては、警告が発生します。 警告を表示して、問題の詳細を確認します。

要件3および4については、次のセクションで詳しく説明します。

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-explorer.png" alt="エクスプローラーのMaterialX書き出しオプション" />

</td>
</tr>
</table>

### 書き出しダイアログ

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

**出力の書き出し**&#x200B;ダイアログの「`MaterialX`」タブでは、選択したグラフ出力をMaterialXファイルに書き出すように設定できます。

書き出しオプションを以下に示します。

`Outputs`セクションには、グループの下にネストされたグラフ出力の一覧が表示されます。\
各出力は識別子別に一覧表示され、上記の要件を満たさない出力には横に警告アイコンが表示されます。 アイコンを合わせると、問題の詳細が表示されます。

チェックされている出力がない場合、または要件を満たす出力がない場合、`Export MaterialX`ボタンは無効になります。

「`Textures`」タブおよび「`Batch textures`」タブと同様に、設定はセッションをホストするSBSファイルに保存されるので、書き出しオプションはグラフやシステム間で保持されます。

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-dialog.png" alt="マテリアルX書き出しダイアログ" />

</td>
</tr>
</table>

| Option | 説明 |
|:--|:--|
| **MaterialXファイル** | 書き出すMaterialXファイルへのパス。<br><br>このフィールドは手動で編集できます。パスが無効で、`Export MaterialX`ボタンが無効な場合は、エラーが発生します。<br>`.mtlx`拡張子がファイル名に自動的に追加されます。 |
| **マップフォルダー** | テクスチャマップがエクスポートされるフォルダーの名前です。<br>空のままにすると、既定ではMaterialXファイルの名前が付けられます。<br><br>このパスは&#x200B;*相対*&#x200B;であり、次の演算子をサポートしています： <br>`/`フォルダー階層を下に移動するには<br>`../`フォルダー階層を上に移動するには<br>`.`、現在の場所を指定するには。<br><br>指定した場所が現在存在しない場合は、自動的に作成されます。<br>無効なパスを指定するとエラーが発生し、`Export MaterialX`ボタンが無効になります。 |
| **形式** | 書き出されるテクスチャマップのファイル形式です。 テクスチャに必要な精度をサポートする書式を選択してください。 |
| **パターン** | 書き出されたテクスチャマップに名前を付けるために使用されるパターン。<br><br>マクロを使用するには、フィールドの矢印ボタンをクリックします。<br><br>既定では、`{usages}`マクロセットは、アンダースコア`_`で区切られたすべての出力使用法を追加します。<br><br>下の&#x200B;**パターン**&#x200B;フィールドには、拡張子なしでエクスポートされたテクスチャ名のプレビューが表示されます。 出力を選択すると、ファイル名のプレビューが表示されます。 |

## 目標マテリアルの定義に従う

ターゲットレンダラとの互換性を確保するには、エクスポートされたMaterialXファイルで、指定されたマテリアル定義に従うマテリアルプロパティを定義する必要があります。

これは、各出力に対して次の項目を確認することで強制されます。

>[!INFO]
>
>現在、Designer *only*&#x200B;は、MaterialXエクスポートのマテリアル定義として[OpenPBR](../../learning-tutorials/essentials/glossary/glossary.md#o)をサポートしています。

### 用途

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

[出力ノード](../nodes-reference-for-com/atomic-nodes/output/output.md)には、出力を接続する必要があるマテリアルプロパティを定義する`Usages`属性があります。

OpenPBRの場合、これらのプロパティの使用識別子は[ここ](../../interface/3d-view/material-properties/material-properties.md#openpbr)に表示されます。

たとえば、出力をマテリアルの&#39;Specularラフネス異方性&#39;プロパティに接続するには、`specularRoughnessAnisotropy`の使用量が必要です。

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-usages.png" alt="MaterialX書き出しダイアログの出力使用法" />

</td>
</tr>
</table>

出力に&#x200B;*複数*&#x200B;のサポートされている使用法がある場合、その値の型が互換性がある場合は、書き出されたMaterialXファイル内の対応するすべてのプロパティに接続されます。 （下記参照）\
出力にサポートされている使用法が&#x200B;*no*&#x200B;個ある場合、出力は書き出されたMaterialXファイルに完全に存在しません。

複数の出力に&#x200B;*同じ*&#x200B;使用量がある場合、書き出されたMaterialXファイルの対応するプロパティには、*最初*&#x200B;の出力のみが接続されます。\
出力の順序は[グラフのプロパティ](../graph-parameters/graph-parameters.md#outputs)で定義されています。

### 値のタイプ

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

出力の値は、接続されているノードによって定義されます。

この値の型は、出力が接続されているマテリアルプロパティの型と&#x200B;*互換性*&#x200B;である必要があります。\
OpenPBRの場合、これらの型は[ここ](../../interface/3d-view/material-properties/material-properties.md#openpbr)に一覧表示されます。

画像の場合、値は次の型にマッピングできます。
* 色： `float3`、`vector3`
* グレースケール： `float`

RAW値（[定数](../nodes-reference-for-com/node-library/values/constant.md)ノードからなど）の場合、型は厳密にそのまま適用されます。

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-value-type.png" alt="MaterialX書き出しの出力値タイプ" />
<i>MaterialXエクスポートの出力値の型： <code>Color</code>はBase colorの型にマップ可能です。<code>float</code>はメタネスの型に一致します。<code>Color</code>はSpecularラフネスの型にマップできないため、警告が発生します。</i>

</td>
</tr>
</table>


## 技術仕様

DesignerはMaterialX **バージョン1.38**&#x200B;を使用しています。

このマテリアルは、`surfacematerial`ルート要素の`surfaceshader`分岐で定義されています。

その分岐では、`SurfaceShader_ND_open_pbr_surface_surfaceshader`ノードを使用してマテリアルを表します。\
ディスプレイスメントは、同じ`surfacematerial`ルート要素の専用`displacementshader`分岐で定義されています。[以下を参照](#displacement)。

+++ サーフェスマテリアルルートの例

```
<surfacematerial name="Material" type="material">
  <input name="surfaceshader" type="surfaceshader" nodename="SurfaceShader_ND_open_pbr_surface_surfaceshader" />
  <input name="displacementshader" type="displacementshader" nodename="geometry_height_displacement" />
</surfacematerial>
```

+++

### テクスチャと値

グラフの出力は、[使用方法](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md#attributes)に従ってそのノードの入力に接続されます。 （用途とマテリアルプロパティ間のマッピングの一覧については、[このページ](../../interface/3d-view/material-properties/material-properties.md#openpbr)を参照してください。）

グラフ出力に&#x200B;*テクスチャ*&#x200B;が提供されている場合、その入力は、そのテクスチャを参照する`SurfaceShader_ND_open_pbr_surface_surfaceshader`ノードの`UsdUVTexture` サブグラフに接続されます。

+++ テクスチャ入力の例

```
<open_pbr_surface name="SurfaceShader_ND_open_pbr_surface_surfaceshader" type="surfaceshader" nodedef="ND_open_pbr_surface_surfaceshader">
  <input name="base_color" type="color3" output="rgb" nodename="base_color_ImageTexture" />
  <input name="base_metalness" type="float" output="r" nodename="base_metalness_ImageTexture" />
  <input name="geometry_coat_tangent" type="vector3" nodename="geometry_coat_tangent_tangentmap" />
  <input name="geometry_normal" type="vector3" nodename="geometry_normal_normalmap" />
  <input name="geometry_tangent" type="vector3" nodename="geometry_tangent_tangentmap" />
  <input name="specular_roughness" type="float" output="r" nodename="specular_roughness_ImageTexture" />
</open_pbr_surface>
```

+++

グラフ出力に&#x200B;*raw値*&#x200B;が指定されている場合、その入力には定数が直接指定されます。

+++ 値の入力例

```
<open_pbr_surface name="SurfaceShader_ND_open_pbr_surface_surfaceshader" type="surfaceshader" nodedef="ND_open_pbr_surface_surfaceshader">
  <input name="base_metalness" type="float" value="0.65" />
  <input name="geometry_coat_normal" type="vector3" value="0.5, 0.5, 1" />
</open_pbr_surface>
```

+++

### ディスプレイスメント

グラフに`height`の使用状況を持つ出力があり、その値が&#x200B;*テクスチャ*&#x200B;である場合、&#39;マテリアル&#39; `surfacematerial`は`displacementshader`入力を使用してディスプレイスメントを示します。

その入力は`geometry_height_displacement`ノード（定義： `ND_displacement_float`）に接続されています。このノードは、グラフの&#x200B;**Height** （使用法： `height`）と&#x200B;**Heightスケール** （使用法： `heightScale`）の出力を提供します。
これらの出力は、ノードの`displacement`入力および`scale`入力にそれぞれ接続されます。

+++ ディスプレイスメント入力の例

```
<displacement name="geometry_height_displacement" type="displacementshader" nodedef="ND_displacement_float">
  <input name="displacement" type="float" nodename="geometry_height_subtract" />
  <input name="scale" type="float" value="2.5" />
</displacement>
```

+++

`displacement`入力(テクスチャ)は`geometry_height_subtract`ノード（定義： `ND_subtract_float`）に接続されています。このノードは、グラフの&#x200B;**Heightレベル** （使用法： `heightLevel`）出力をHeightテクスチャに引きます。
この使用方法を使用する出力がグラフに存在しない場合は、デフォルト値の0.5が使用されます。

+++ Heightの減算の例

```
<subtract name="geometry_height_subtract" type="float" nodedef="ND_subtract_float">
  <input name="in1" type="float" output="r" nodename="geometry_height_ImageTexture" />
  <input name="in2" type="float" value="0.5" />
</subtract>
```

+++

>[!INFO]
> 
> グラフが&#39;Height&#39;出力を備えている限り、`displacementshader`分岐がMaterialXファイルに存在します。
> 
> ただし、&#39;Heightスケール&#39;と&#39;Heightレベル&#39;の出力は、ディスプレイスメントをエクスポートするために&#x200B;*必要ではありません*。\
> 次の場合には、それぞれデフォルト値の1.0と0.5が使用されます。
>
> * グラフには`heightScale` / `heightLevel`の使用状況を持つ出力がありません。
> * グラフには予期された使用法を含む出力がありますが、その値は現在サポートされていない&#x200B;*テクスチャ*&#x200B;です。

`height`、`heightScale`、および`heightLevel`の使用法を使用してディスプレイスメントを明示的に設定するグラフ出力の例を次に示します。

![materialx-export-Height-outputs.png](export-materialx.resources/materialx-export-height-outputs.png){align="center" width="80%" zoomable="yes"}\
*`heightScale`の使用方法は、&#39;Heightスケール&#39;出力で設定されています。*

### カラーマネジメント

レンダラー間で視覚的な一貫性を保つため、Designerで書き出したMaterialXファイルでは、テクスチャと値のカラースペースを定義します。

#### 作業カラースペース

これはヘッダーで定義され、明示的なカラースペースを指定しないすべての入力に使用されます。

```
<materialx version="1.38" colorspace="lin_rec709_scene">
```

#### テクスチャと値のカラースペース

ほとんどの場合、入力値には`colorspace`属性が定義され、値またはテクスチャのカラースペースが指定されます。\
この属性は、ヘッダーで定義されている作業カラースペースを上書きします。

**テクスチャ**&#x200B;では、ファイルパスの横の`UsdUVTexture`入力レベルで定義されています。

```
# Base color
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
  <input name="file" type="filename" value="openPBRCoat/baseColor.tif" colorspace="srgb_rec709_scene" />
  <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
(...)
# Metalness
<UsdUVTexture name="base_metalness_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openPBRCoat/metalness_metallic.tif" colorspace="raw" />
      <input name="st" type="vector2" nodename="base_metalness_PrimvarReader" />
    </UsdUVTexture>
```

**値**&#x200B;については、定数値の横の`surfaceshader`入力レベルで定義され、*レンダリングされた色のみ*&#x200B;に対して定義されます。 （`raw`カラースペースは省略されます）。

```
<open_pbr_surface name="Surface" type="surfaceshader">
  <input name="base_color" type="color3" value="0.2, 0.35, 0.6" colorspace="srgb_rec709_scene" />
  <input name="base_metalness" type="float" value="0.65" />
```

#### カラースペースとカラーマネジメントシステム

テクスチャおよび値に使用される主なカラースペースは、*rawデータ*&#x200B;を表すかどうか（例：通常、ラフネス、メタネス）または&#x200B;*レンダリングされた色*&#x200B;を表すかどうか（例：base color、発光カラー）によって2つあります。\
rawデータには常に`raw`が使用されますが、レンダリングされる色のカラースペースはDesignerで使用されるカラーマネジメントシステム(CMS)によって異なります。

書き出されたMaterialXファイルで使用されるカラースペースの概要：

| CMS | 作業カラースペース | データ入力 | カラー入力 |
|:--|:--|:--|:--|
| **レガシ** | `lin_rec709_scene` | `raw` | `srgb_rec709_scene` |
| **OCIO** | 設定ファイルから | `raw` | 設定ファイルから |
