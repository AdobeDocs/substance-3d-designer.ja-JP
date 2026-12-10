---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/mdl-graphs/substance-compositing-graphs-and-mdl-materials.html"
breadcrumb-title: ""
description: Substance 3D DesignerでSubstance合成グラフとMDL マテリアルを組み合わせてマテリアルを作成する方法を説明します。
helpx_creative_field: ""
helpx_description: Designer > MDL graphs > Substance graphs and MDL materials
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: グラフとMDL マテリアル
user-guide-description: ""
user-guide-title: ""
source-git-commit: 6fd5e0c050832186f4395b8b2e99b252b47d6c4b
workflow-type: tm+mt
source-wordcount: '713'
ht-degree: 1%
---

# グラフとMDL マテリアル

このページでは、[グラフ](../../compositing-graphs/substance-compositing-graphs.md)とMDL グラフの相乗効果、およびSubstanceグラフ[出力](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)のテクスチャをMDL グラフ入力に接続する方法について説明します。

## 概要

グラフの出力は、次の2つの方法でMDL マテリアルの&#x200B;*表示されるパラメーターに渡すことができます*。

現在3Dビューで適用されているMDL マテリアルに&#x200B;*[variating](../../mdl-graphs/main-mdl-graph-concepts/main-mdl-graph-concepts.md)*&#x200B;型の表示されるパラメーターがある場合 – この型は、[表示されるパラメーター](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)のプロパティの<b>型修飾子</b>オプションを使用して設定される可能性があり、これらは&#x200B;*テクスチャ*&#x200B;に接続できます：

* <b>Color</b>パラメーターは、RGBA テクスチャに接続できます
* グレースケールテクスチャの<b>浮動小数</b>パラメーター

その場合、生の一様値は、変化する値を提供するテクスチャサンプラーに置き換えられます。 これらのサンプラーには、表示されるパラメーターで定義された<b>usage</b>属性があります。この使用状況により、Designerは、*一致する使用状況*&#x200B;によって、Substanceグラフが出力したテクスチャをMDL マテリアル内の適切なパラメーターに接続できます。

## 3D ビューのSubstanceグラフ

Substanceのグラフに「<b>3D ビューで出力を表示</b>」オプションを使用するか、Substanceのグラフを<b>エクスプローラー</b>パネルから<b>3Dビュー</b>にドラッグすると、出力は、3Dビューに現在表示されているMDL マテリアルの&#x200B;*一致する使用法*&#x200B;の表示されるパラメーターに接続されます。

Substance グラフの個々のテクスチャは、識別子に関係なく、Substance グラフノードのRMBを押して3Dビューにドラッグすることで、テクスチャサンプリングをサポートする任意のMDL マテリアルパラメータに接続できます。 使用可能なサンプラーの使用状況のリストが表示され、選択したテクスチャの使用目的を選択できます。

![MDL グラフ入力の表示](substance-compositing-graphs-and-mdl-materials.resources/mdl-graph-inputs-samplers.png "MDL グラフ入力の表示")

*グラフが出力したテクスチャは、3D ビュー内のMDL グラフの表示されるパラメーターに接続されています*

## MDL グラフのSubstanceグラフ

グラフインスタンスは、<b>エクスプローラー</b>パネルからMDL グラフにドラッグして、MDL グラフに直接配置できます。 <b>Substance 3Dファイル</b> (SBS)と<b>Substance 3Dアセットファイル</b> (SBSAR)の両方のSubstanceグラフをMDL グラフで使用できます。

+++Substance 3DファイルからのSubstanceグラフ(SBS)
![MDL グラフのSBSファイルからグラフをSubstanceする](substance-compositing-graphs-and-mdl-materials.resources/mdl-sbs-instance-hl.png "MDL グラフのSBSファイルからグラフをSubstanceする")



MDL グラフ&#x200B;*の[Substance 3Dファイル](../../before-you-start/overview/overview.md) (SBS)の*[&#x200B; Substance グラフ](../../compositing-graphs/substance-compositing-graphs.md)インスタンス

+++

+++Substance 3Dアセット(SBSAR)からのSubstanceグラフ
![MDL グラフ内のSbsar ファイルからのSubstanceグラフ](substance-compositing-graphs-and-mdl-materials.resources/mdl-sbsar-instance-hl.png "MDL グラフ内のSbsar ファイルからのSubstanceグラフ")



MDL グラフ&#x200B;*の[Substance 3D グラフ](../../before-you-start/overview/overview.md) (SBSAR)の*[&#x200B;アセット](../../compositing-graphs/substance-compositing-graphs.md)インスタンス

+++

グラフインスタンスが作成されると、次の機能を持つ&#x200B;*node*&#x200B;として表示されます。

* グラフの出力ごとに&#x200B;*型指定された出力*&#x200B;コネクター。 出力データは次のように入力されます。
  * RGBAビットマップ：カラー（可変）
  * グレースケールビットマップ：浮動小数（可変）
  * 値：値のタイプと一致させます（可変）
* グラフが出力するテクスチャのマップに使用するUV座標を指定する型UV座標の&#x200B;*input*&#x200B;です。 接続しないままにしておくと、デフォルト値はUV空間のXとYのクラシック0-1線形グラデーションになります
* ノードはグラフのラベルの後に&#x200B;*ラベル付き*、またはラベルが定義されていない場合は識別子で、最初のビットマップ出力はサムネールとして表示されます

ノードプロパティを使用すると、Substance グラフの&#x200B;*すべての動的プロパティ*&#x200B;を変更できます：

* 出力サイズ
* ランダムシード
* 入力パラメーター
* …

ノードプロパティでは、MDL マテリアルでのテクスチャの&#x200B;*マップ*&#x200B;方法に固有のパラメーターも設定できます。

* タイリング
* 物理サイズを使用
* 法線形式
* タンジェントスペース

グラフインスタンスノードの出力は、MDL グラフ内の一致型の任意のノード入力に接続することができる。

<b>SBS基本パラメーター</b>セクションのパラメーターを変更する場合、<b>Substanceエンジン</b>を使用し、MDL グラフグラフ出力上に&#x200B;*パフォーマンスオーバーヘッド*&#x200B;を伴う1つ以上のSubstance計算ーを再計算する必要があることに注意してください。 3Dビューで適用されたMDL グラフでインスタンス化されたSubstanceグラフを&#x200B;*変更*&#x200B;すると、パフォーマンスに影響が出ると予想されます。

>[!WARNING]
>
> MDL グラフでSubstanceグラフを使用してMDL グラフを書き出す場合、Substanceグラフ出力をビットマップにベイクし、書き出されたMDLファイルにバンドルされたテクスチャとして書き出します。 つまり、書き出されたMDLファイルでグラフのパラメトリックな性質が&#x200B;*失われた*&#x200B;ということです。
