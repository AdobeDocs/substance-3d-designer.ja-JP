---
title: ミラー範囲を繰り返す
description: Designer > Substance合成グラフ >ノード合成のノードリファレンスグラフ > Substanceライブラリ> SDF 関数 >オペレータ>ミラー範囲の繰り返し
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '248'
ht-degree: 1%
---

# ミラー範囲を繰り返す

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ミラー範囲の繰り返しアイコン](./3d-sdf-op-repeat-mirror.png "ミラー範囲の繰り返し")

**イン：** SDF 関数 >演算子

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

SDFシェイプをX、Y、Zの正または負の軸に一定の間隔で何度もミラーおよび複製します。<br>この演算子は、図形を繰り返すたびに鏡像を作成します。 これにより、視覚的には、シェイプの元の方向と反転したコピーが交互になります。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **SDF** *浮動小数* | 入力されたSDFシェイプ。 |
| **金額+** *整数3* | 正のX、Y、Z軸に沿った複製量。<br><br><i>既定： (2, 0, 0)</i> |
| **金額 –** *整数3* | 負のX、Y、Z軸に沿った複製量。<br><br><i>既定： (2, 0, 0)</i> |
| **間隔</b> *浮動小数3* | 各複製間のワールド空間。<br><br>間隔は三次ヘルパーで表示されます。このサイズは、X、Y、Z方向の重複部分の間隔です。 間隔は<b>原点から始まり**そこから対称的に増加します。<br><br><i>既定： (2, 2, 2)</i> |
| **原点** *浮動小数3* | 複製するSDFシェイプの中心を定義します。<br><br>原点は、三次ヘルパーの中心位置によって視覚化されます。<br><br><i>既定： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
