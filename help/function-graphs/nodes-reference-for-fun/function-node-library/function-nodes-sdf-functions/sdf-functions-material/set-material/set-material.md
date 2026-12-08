---
title: マテリアルを設定
description: SDFシーンのマテリアルのbase color、ラフネス、金属化を設定します。
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '113'
ht-degree: 7%
---

# マテリアルを設定

<table style="border: 0">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![マテリアルアイコンの設定](set-material.png "マテリアルの設定")

<b>In:</b> 3D関数> マテリアル

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

SDFシーンのマテリアルのbase color、ラフネス、金属化を設定します。

これらの値は、[Shape splatter v2](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md)の出力で、すべてのスプラッタSDFシェイプに対して取得できます。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
|----------------------------|----------------------------------|
| **SDF シーン** *浮動小数* | 入力SDF シーン。 |
| **Base color** *浮動小数3* | 設定するbase color値。 |
| **メタル** *浮動小数* | 設定するメタネス値。 |
| **ラフネス** *浮動小数* | 設定するラフネス値。 |
