---
title: オフセットP
description: Designer > Substance合成グラフ >ノード合成のリファレンスグラフ > Substanceライブラリ> SDF 関数 > 変形 >オフセットP
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '144'
ht-degree: 2%
---

# オフセットP

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![オフセットPアイコン](./3d-sdf-transform-offset-p.png "オフセットP")

**イン：** SDF 関数 >変形

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

ベクトルに沿ってワールド空間をオフセットします。<br>出力の変形されたワールド位置は、この変形されたワールド空間で定義するために、ほとんどのSDF 関数の<b>P</b>入力に接続できます。<br><br><i>ヒント：</i> P変形は連鎖できますが、結果は演算の順序に依存することに注意してください。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **オフセット** *浮動小数3* | ワールド空間がX、Y、Z方向にオフセットされる距離。 |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
