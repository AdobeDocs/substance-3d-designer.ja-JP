---
title: キャップ付き円錐2ポイント
description: Designer > Substance合成グラフ >ノードリファレンスのSubstance合成グラフ >ノードライブラリ> SDF 関数 >プリミティブ>キャップコーン2ポイント
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 2%
---

# キャップ付き円錐2ポイント

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![円錐形の2ポイントアイコン](./3d-sdf-capped-cone-2-points.png "円錐形の2ポイント")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

底面と上面の位置によって定義される、キャップされた円錐のSDF 関数。<br>底面と上面の半径を調整できます。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **職位ベース** *浮動小数3* | 円錐の底面の位置です。<br><br><i>既定値： (0, 0, 0)</i> |
| **上位** *浮動小数3* | 円錐の上部の位置です。<br><br><i>既定値： (0, 0, 1)</i> |
| **Radiusベース** *浮動小数* | 円錐の底面の半径です。<br><br><i>既定値： 0.5</i> |
| **半径の上** *浮動小数* | 円錐の上面の半径。<br><br><i>既定値： 0.2</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
