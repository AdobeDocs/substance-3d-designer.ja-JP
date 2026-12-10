---
title: キャップ付き円錐
description: Designer > Substance合成グラフ >ノードリファレンスのSubstance合成グラフ >ノードライブラリ> SDF 関数 >プリミティブ>キャップコーン
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '145'
ht-degree: 2%
---

# キャップ付き円錐

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![円錐形のキャップアイコン](./3d-sdf-capped-cone.png "円錐形キャップ")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

調節可能な底面半径と上部半径のキャップされた円錐用のSDF 関数。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **Radiusベース** *浮動小数* | 円錐の底面の半径です。<br><br><i>既定値： 0.5</i> |
| **半径の上** *浮動小数* | 円錐の上面の半径。<br><br><i>既定値： 0.2</i> |
| **Height** *浮動小数* | 底からキャップされた円錐のZアップHeight。<br><br><i>既定値： 1</i> |
| **中央位置** *浮動小数3* | キャップされた円錐の基点のワールド空間位置。<br><br><i>既定値： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
