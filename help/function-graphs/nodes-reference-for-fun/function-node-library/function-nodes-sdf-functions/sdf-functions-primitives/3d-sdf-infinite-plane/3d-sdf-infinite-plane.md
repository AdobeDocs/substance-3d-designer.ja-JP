---
title: 無限平面
description: Designer > Substance合成グラフ >ノードリファレンスのSubstance合成グラフ > Node library > SDF 関数 >プリミティブ> Infinite plane
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '138'
ht-degree: 2%
---

# 無限平面

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![無限平面アイコン](./3d-sdf-infinite-plane.png "無限平面")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

方向と位置を調整できる無限平面のSDF 関数。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **通常** *浮動小数3* | 無限の平面のワールド空間法線ベクトル。このベクトルは、その方向を制御します。<br>ベクトルが正規化されています。<br><br><i>既定値： (0, 0, 1)</i> |
| **中央位置** *浮動小数* | 平面の基点のワールド空間位置。ワールド原点から平面の法線に沿った距離です。<br><br><i>既定値： 0</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
