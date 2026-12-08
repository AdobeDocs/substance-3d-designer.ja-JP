---
title: 交差サーフェス
description: Designer > Substance合成グラフ >ノード合成のリファレンスグラフ > Substanceライブラリ> SDF 関数 >オペレータ> Intersection surface
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '106'
ht-degree: 3%
---

# 交差サーフェス

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![交差サーフェスアイコン](./3d-sdf-op-intersection-surface.png "交差サーフェス")

**イン：** SDF 関数 >演算子

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

別のSDF図形と交差する基本SDF図形の部分のサーフェスを、Thicknessを調整して返します。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **基本SDF** *浮動小数* | 作成されるサーフェスの基になるSDFシェイプ。 |
| **交差するSDF** *浮動小数* | 基本SDFシェイプと交差するSDFシェイプ。 |
| **Thickness** *浮動小数* | 結果のサーフェスのThickness。<br><br><i>既定： 0.02</i> |
