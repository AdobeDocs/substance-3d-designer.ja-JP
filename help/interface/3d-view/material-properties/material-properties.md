---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/interface/3d-view/material-properties.html"
breadcrumb-title: ""
description: 3Dビューでマテリアルプロパティを設定し、3DオブジェクトでSubstanceマテリアルがどのように表示されるかをプレビューして調整します。
helpx_creative_field: ""
helpx_description: Designer > Interface > 3D View > Material properties
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: マテリアルのプロパティ
user-guide-description: ""
user-guide-title: ""
source-git-commit: 8c00de634e31b4f71866b51f65904f33d032fe70
workflow-type: tm+mt
source-wordcount: '1403'
ht-degree: 28%
---

# マテリアルのプロパティ

[3D ビュー](../../../interface/3d-view/3d-view.md)は、*シェーダー*と呼ばれるプログラムを使用してモデルの表面をレンダリングします。 シェーダーはマテリアルを定義します
モデルの外観のさまざまな側面に影響を与えるプロパティのリストを使用して、モデルに適用されます。

3D ビューの&#x200B;**マテリアル**&#x200B;メニューを使用すると、シーンの各マテリアルに使用されているシェーダーを確認できます。

## OpenPBR

Designerでは、初期設定で[OpenPBR](https://academysoftwarefoundation.github.io/OpenPBR/) マテリアルモデルが使用され、異方性などのいくつかの複雑なエフェクトがサポートされています。
送信とファズ。

Designerに含まれているデフォルトの[グラフテンプレート](../../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md#graph-templates)と[マテリアルサンプル](../../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md#material-samples)は、すべてOpenPBRモデルに基づいています。

このシェーダーのプロパティは、[OpenPBRパラメーター参照](https://academysoftwarefoundation.github.io/OpenPBR/#parameterreference)に従い、ラスタライザー間で&#x200B;*共有*されます。
GPUパストレーサーとOpenGL [3Dレンダラー](../3d-renderers/3d-renderers.md)。

+++ UV

| パラメーター | 使用識別子 | タイプ | デフォルト | 説明 |
|---|---|---|---|---|
| タイリング | `tiling` | 浮動小数 | 1.0 | 1つのUVセル内のテクスチャの繰り返し回数です。この値が<br/>大きいほど、テクスチャの繰り返し回数が多くなります。 |
| グラフからの物理サイズを有効にする | その他 | ブーリアン | 偽 | マテリアルを適切な尺度で表すために、グラフの[物理サイズ](../../../compositing-graphs/graph-parameters/graph-parameters.md)<br/>に従ってタイリングを自動調整します。 |
| UV スケール | `uvScale` | Float2 | 1.0, 1.0 | UとVに別々の係数でタイリングのスケールを調整します。<br/>値が大きいほど、テクスチャの繰り返しが多くなります。 |

+++

+++ ベース

| パラメーター | 使用識別子 | タイプ | デフォルト | 説明 |
|---|---|---|---|---|
| 重み付け | `baseWeight` | 浮動小数 | 1.0 | 拡散反射のメタリックベースからの反射の強さに関する乗数。 |
| カラー | `baseColor` | 浮動小数3 (RGB) | 0.8, 0.8, 0.8 | 拡散反射およびメタリックベースからの反射のカラー。 |
| 金属度 | `metalness` | 浮動小数 | 0.0 | ベースマテリアルのメタリックの度合いを指定します。 （純粋誘電体から純粋金属に塩基をダイヤルします） |
| 拡散ラフネス | `diffuseRoughness` | 浮動小数 | 0.0 | 拡散反射のラフネス。 値を大きくすると、サーフェスが平らになります。 |

+++

+++ スペキュラ

| パラメーター | 使用識別子 | タイプ | デフォルト | 説明 |
|---|---|---|---|---|
| 重み付け | `specularWeight` | 浮動小数 | 1.0 | スペキュラ反射を乗算します。 |
| カラー | `specularColor` | 浮動小数3 (RGB) | 1.0, 1.0, 1.0 | Specular反射の色です。 （金属の物理的なエッジの濃淡、<br/>および誘電体の非物理的な全体的な濃淡を制御します） |
| 粗さ | `specularRoughness` | 浮動小数 | 0.3 | Specularリフレクションのラフネス。 値が小さいほど反射がよりシャープになり、<br/>値が大きいほど反射がぼやけます。 |
| 異方性 | `specularAnisotropy` | 浮動小数 | 0.0 | 金属/誘電体基体のラフネスの方向バイアスにより、正接方向に沿ってますます伸縮されたハイライトが<br/>なります。 |
| IOR | `specularIOR` | 浮動小数 | 1.5 | 誘電体ベースの屈折率。 |

+++

+++ 透過

| パラメーター | 使用識別子 | タイプ | デフォルト | 説明 |
|---|---|---|---|---|
| 重み付け | `transmissionWeight` | 浮動小数 | 0.0 | 透明および不透明な誘電基体の間の混合重量。<br/>値が大きいほど、マテリアルは透明になります。 |
| カラー | `transmissionColor` | 浮動小数3 (RGB) | 1.0, 1.0, 1.0 | ビールの法則的なサーフェス下の吸収<br/>による透明なベースのカラーを制御します。 |
| Depth | `transmissionDepth` | 浮動小数 | 0.0 | ビールの法則に従って、<br/>光が`transmission_color`になる前に透明な土台の中を光が進む距離を指定します。 |
| 散布図 | `transmissionScatter` | 浮動小数3 (RGB) | 0.0, 0.0, 0.0 | 透明なベースの内部で体積的に拡散する光のカラーを制御します。 |
| 異方性 | `transmissionAnisotropy` | 浮動小数 | 0.0 | 透明なベースの体積散乱<br/>の方向バイアスまたは異方性の量。 |
| 分散スケール | `transmissionDispersionScale` | 浮動小数 | 0.0 | 分散の量を線形にスケールします。 |
| アッベ数 | `transmissionAbbeNumber` | 浮動小数 | 20.0 | 誘電媒体の物理的なアッベ数。波長ごとに屈折の屈折率が<br/>変化する程度を表します。 |

+++

+++ サブサーフェス

| パラメーター | 使用識別子 | タイプ | デフォルト | 説明 |
|---|---|---|---|---|
| 重み付け | `subsurfaceWeight` | 浮動小数 | 0.0 | 不透明な誘電体ベースを<br/>拡散反射と表面化散乱の間でダイヤルする混合重量です。 |
| カラー | `subsurfaceColor` | 浮動小数3 (RGB) | 0.8, 0.8, 0.8 | サブサーフェススキャッタリング媒質の、観察される反射のカラー。 |
| 半径 | `subsurfaceRadius` | 浮動小数 | 1.0 | サブサーフェススキャッタリングの平均自由行程の長さスケール。 |
| 半径スケール | `subsurfaceRadiusScale` | 浮動小数3 (RGB) | 1.0, 0.5, 0.25 | subsurface_radiusに対するRGB乗数。チャンネルごとのスキャッタリング<br/>平均フリーパスを指定します。 |
| 異方性 | `subsurfaceAnisotropy` | 浮動小数 | 0.0 | 表面化散乱の位相関数を制御します。0<br/>は光を均等に散乱し、正の値は散乱を前方に、負の値は散乱を後方に向けます。<br/> |

+++

+++ コート

| パラメーター | 使用識別子 | タイプ | デフォルト | 説明 |
|---|---|---|---|---|
| 重み付け | `coatWeight` | 浮動小数 | 0.0 | マテリアルの上にある反射性のクリアコート層の存在感の重み。<br/>自動車のペイントや油性層などのマテリアルに使用します。 |
| カラー | `coatColor` | 浮動小数3 (RGB) | 1.0, 1.0, 1.0 | コート内での吸収に起因する、クリアコートレイヤーの透明のカラー。 |
| 粗さ | `coatRoughness` | 浮動小数 | 0.0 | クリアコートの反射のラフネス。<br/>値が小さいほど、反射がシャープになります。 |
| 異方性 | `coatAnisotropy` | 浮動小数 | 0.0 | クリアコート層<br/>のラフネスの方向バイアスにより、コートの正接に沿ってハイライトが徐々に伸縮されます。 |
| IOR | `coatIOR` | 浮動小数 | 1.6 | クリアコートレイヤーの屈折率。 |
| 暗くする | `coatDarkening` | 浮動小数 | 1.0 | 物理的なコートの暗化効果を調整します。 |

+++

+++ ファズ

| パラメーター | 使用識別子 | タイプ | デフォルト | 説明 |
|---|---|---|---|---|
| 重み付け | `fuzzWeight` | 浮動小数 | 1.0 | ファズ層の存在重量。マイクロファイバーの近似に使用できます。<br/>ビロードやサテンなどの布地やDust粒に使用できます。 |
| カラー | `fuzzColor` | 浮動小数3 (RGB) | 1.0, 1.0, 1.0 | ファズレイヤーのカラー。 |
| 粗さ | `fuzzRoughness` | 浮動小数 | 0.5 | ファズレイヤーのラフネス。 |

+++

+++ 放射

| パラメーター | 使用識別子 | タイプ | デフォルト | 説明 |
|---|---|---|---|---|
| 輝度 | `emissionLuminance` | 浮動小数 | 0.0 | 輝度 (ニト単位) で表した、放射される光の量。 |
| カラー | `emissionColor` | 浮動小数3 (RGB) | 1.0, 0.0, 0.0 | 放射される光のカラー。 |

+++

+++ 薄膜

| パラメーター | 使用識別子 | タイプ | デフォルト | 説明 |
|---|---|---|---|---|
| 重み付け | `thinFilmWeight` | 浮動小数 | 0.0 | 薄膜のカバレッジの重さ。<br/>マルチトーンのカーペイントやシャボン玉などのマテリアルに使用します。 |
| 厚み | `thinFilmThickness` | 浮動小数 | 0.5 | 基材上の薄膜層のThickness。 （マイクロメートル） |
| IOR | `thinFilmIOR` | 浮動小数 | 1.4 | 薄膜の屈折率。 |

+++

+++ ジオメトリ

| パラメーター | 使用識別子 | タイプ | デフォルト | 説明 |
|---|---|---|---|---|
| 不透明度 | `opacity` | 浮動小数 | 1.0 | マテリアル全体の不透明度。 |
| 薄壁 | `thinWalled` | ブーリアン | 偽 | trueの場合、サーフェスは両面で、非常に薄いシェルを表します。<br/>葉や紙など、非常に幾何学的に細いオブジェクトに適しています。 |
| 法線 | `normal` | 浮動小数3 (RGB) | 0.5, 0.5, 1.0 | サーフェスのジオメトリ法線を入力します。 |
| 正接 | `tangent` | 浮動小数3 (RGB) | 1.0, 0.5, 0.0 | ジオメトリ正接を入力します。 |
| コート法線 | `coatNormal` | 浮動小数3 (RGB) | 0.5, 0.5, 1.0 | コートレイヤーの法線を入力します。 |
| コート正接 | `coatTangent` | 浮動小数3 (RGB) | 1.0, 0.5, 0.0 | コートレイヤーのジオメトリ正接を入力します。 |
| 高さ | `height` | 浮動小数 | 0.5 | 法線の方向のディスプレイスメント（またはバンプ）の量。<br/>HeightがHeightレベルと等しい場合、ディスプレイスメントはありません。<br/>ディスプレイスメントは、非摂動、<br/>ブレンド法線サーフェスに対するサーフェス位置のスカラー変化です。<br/>テッセレーションされたディスプレイスメントが不可能または望ましくない場合、<br/>Heightはバンプマップとして実装される場合があります。 |
| 高さレベル | `heightLevel` | 浮動小数 | 0.5 | Heightなしの値（ゼロレベル値）に対応するディスプレイスメントの値。<br/>Heightレベルは、ディスプレイスメントされていないオブジェクトのサーフェスに対して相対的に<br/>変位します（スケールまたは反転はしません）。<br/>Heightレベルが0の場合、すべてのディスプレイスメントは上になります。<br/>Heightレベルが1の場合、すべてのディスプレイスメントはサーフェスの下にありますが、スケールと方向は変わりません<br/>同じです。 |
| 高さスケール | `heightScale` | 浮動小数 | 1.0 | ディスプレイスメントまたはバンプのスケール（シーン空間単位）。<br/>スケールの大きさと向きは、Heightレベルの値に依存しません。 |

+++

### 既存のグラフとの互換性

一部のマテリアルプロパティは、Designerに含まれている他のモデルと比較して使用識別子が異なります。
Designerでは、一部の識別子が自動的に照合され、デフォルトモデルとしてのOpenPBRとの互換性が確認されます。

+++ 従来のOpenPBR使用へのマッピング

| レガシー | OpenPBR |
|---|---|
| メタリック | 金属性 |
| specularEdgeColor | specularColor |
| ラフネス | specularRoughness |
| anisotropyLevel | specularRoughnessAnisotropy |
| IOR | specularIOR |
| absorptionColor | transmissionColor |
| absorptionDistance | transmissionDepth |
| translucency | subsurfaceWeight |
| scatteringColor | subsurfaceColor |
| scatteringDistance | subsurfaceRadius |
| scatteringDistanceScale | subsurfaceRadiusScale |
| coatOpacity | coatWeight |
| sheenOpacity | fuzzWeight |
| sheenColor | fuzzColor |
| sheenRoughness | fuzzRoughness |
| 発光 | emissionColor |

+++

### アンビエントオクルージョン

ambient occlusionプロパティは、OpenPBRモデルの&#x200B;*要素*&#x200B;要素ではありませんが、**ラスタライザ**&#x200B;および&#x200B;**OpenGL** [3Dレンダラー](../3d-renderers/3d-renderers.md)のシェーディング OpenPBR マテリアルでは引き続きサポートされています。

| パラメーター | 使用識別子 | タイプ | デフォルト | 説明 |
|---|---|---|---|---|
| アンビエントオクルージョン | `ambientOcclusion` | 浮動小数 | 1.0 | 閉塞部を暗くするAmbient occlusionマップ。<br/>白(1.0)は完全に明るくなったことを意味し、黒(0.0)は完全に暗くなったことを意味します。 |

### 参考文献

OpenPBRの詳細については、次のリソースを参照してください。

* [Adobeブログ記事](https://blog.adobe.com/en/publish/2023/08/08/openpbr-strengthens-interoperability-enabling-enhanced-creativity)
* [ホワイトペーパー](https://academysoftwarefoundation.github.io/OpenPBR/)
* [GitHubでのAdobeのOpenPBR BSDF](https://github.com/adobe/openpbr-bsdf)
* [Designer 16.0:OpenPBRのサポート](../../../release-notes/version-16-0/version-16-0.md#openpbr-support)

<a name="adobe-standard-material"></a>

## Adobe Standard Material

Adobe Standard Material(ASM)モデルはDesigner 11.2で導入されたもので、Designerのデフォルトシェーダーです
バージョン15.1まで。

Designerは新しいデフォルトモデルとしてOpenPBRに移行されますが、ASMは引き続き含まれ、そのプロパティも共有されます
ラスタライザー、GPUパストレーサー、OpenGL [3Dレンダラー](../3d-renderers/3d-renderers.md)全体。

モデルは、[こちら](https://experienceleague.adobe.com/ja/docs/substance-3d/general-knowledge/asm/adobe-standard-material)で文書化されています。

<a name="usdpreviewsurface"></a>

## UsdPreviewSurface

UsdPreviewSurfaceモデルの目的は、互換性を高める基本的な機能セットを使用してマテリアルをプレビューすることです
USDやHydraを含むレンダラー間

Designerでは、このマテリアルモデルはラスタライザーおよびGPUパストレーサー[3Dレンダラー](../3d-renderers/3d-renderers.md)でのみサポートされます。

モデルは、[こちら](https://openusd.org/dev/spec_usdpreviewsurface.html)で文書化されています。
