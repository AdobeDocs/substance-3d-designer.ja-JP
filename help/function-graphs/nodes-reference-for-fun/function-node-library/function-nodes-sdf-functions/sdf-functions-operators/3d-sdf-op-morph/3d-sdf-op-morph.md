---
title: モーフ
description: Designer/Substance合成グラフ/ノード合成の参照Substance合成グラフ/Node library/SDF 関数/演算子/モーフ
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '104'
ht-degree: 3%
---

# モーフ

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![モーフアイコン](./3d-sdf-op-morph.png "モーフ")

**イン：** SDF 関数 >演算子

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

基本SDF形状と対象SDF形状のリニア補間を調整可能な混合係数に基づいて返します。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **基本SDF** *浮動小数* | 基本SDFシェイプ。 |
| **対象のSDF** *浮動小数* | 対象のSDFシェイプ。 |
| **ミックス要素** *浮動小数* | 入力シェイプのモーフィングに使用するミックス係数。0は基本シェイプ、1はターゲットシェイプです。 |
