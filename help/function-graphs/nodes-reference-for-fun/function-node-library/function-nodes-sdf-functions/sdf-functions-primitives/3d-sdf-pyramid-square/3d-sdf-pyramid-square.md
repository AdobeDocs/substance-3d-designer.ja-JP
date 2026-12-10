---
title: ピラミッド正方形
description: Designer > Substance合成グラフ >ノード合成のリファレンスグラフ > Substanceライブラリ> SDF 関数 >プリミティブ> ピラミッドスクエア
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '140'
ht-degree: 2%
---

# ピラミッド正方形

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ピラミッド正方形のアイコン](./3d-sdf-pyramid-square.png "ピラミッド正方形")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

Heightとベースの位置を調整できる、正方形のベースを持つピラミッド用SDF 関数です。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **Height** *浮動小数* | ピラミッドの頂点の底からのZアップHeightです。<br><br><i>既定値： 1</i> |
| **基本サイズ** *浮動小数* | 角錐の底面のエッジの長さ。<br>すべてのエッジが同じ長さです。<br><br><i>既定： 1</i> |
| **基本位置** *浮動小数3* | ピラミッドの底面のワールド空間位置です。<br><br><i>既定値： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
