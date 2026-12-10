---
title: メタネスの設定
description: SDF シーンのマテリアルのメタル化を設定します。
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 4%
---

# メタネスの設定

<table style="border: 0">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![メタルの設定アイコン](set-metalness.png "メタルの設定")

**In:** 3D関数> マテリアル

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

SDF シーンのマテリアルのメタル化を設定します。

この値は、[シェイプスプラッタv2](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md)の&#x200B;*SDFメタネス*&#x200B;出力で、スプラッタされたすべてのSDFシェイプについて取得できます。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
|--------------------------|-----------------------------|
| **SDF シーン** *浮動小数* | 入力SDF シーン。 |
| **メタル** *浮動小数* | 設定するメタネス値。 |
