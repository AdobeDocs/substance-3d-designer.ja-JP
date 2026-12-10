---
title: 楕円体
description: Designer/Substance合成グラフ/ノード合成の参照グラフ/Substanceライブラリ/SDF 関数/プリミティブ/楕円体
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '120'
ht-degree: 3%
---

# 楕円体

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![準拠楕円体アイコン](./3d-sdf-ellipsoid.png "準拠楕円体")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

楕円体のSDF 関数は、調整可能な三次元の半径の丸みを帯びた形状です。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **半径** *浮動小数3* | X、Y、Zの楕円体の半径。<br><br><i>既定： (0.35、0.35、0.5)</i> |
| **中央位置** *浮動小数3* | 準拠楕円体の基点のワールド空間位置。<br><br><i>既定： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
