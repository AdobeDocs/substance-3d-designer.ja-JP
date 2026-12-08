---
title: 円錐
description: Designer > Substance合成グラフ >ノードリファレンスのSubstance合成グラフ >ノードライブラリ> SDF 関数 >プリミティブ> 円錐
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '125'
ht-degree: 4%
---

# 円錐

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![円錐アイコン](./3d-sdf-cone.png "円錐")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

Height、半径、および位置を調整できる円錐のSDF 関数。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **半径** *浮動小数* | 円錐の底面の半径。<br><br><i>既定値： 0.5</i> |
| **Height** *浮動小数* | 円錐の底からの頂点のZアップHeight。<br><br><i>既定値： 1</i> |
| **中央位置** *浮動小数3* | 円錐の基点のワールド空間位置。<br><br><i>既定値： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
