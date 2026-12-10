---
title: ピラミッド
description: Designer > Substance合成グラフ >ノードリファレンスのSubstance合成グラフ >ノードライブラリ> SDF 関数 >プリミティブ> ピラミッド
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '131'
ht-degree: 4%
---

# ピラミッド

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ピラミッドアイコン](./3d-sdf-pyramid.png "ピラミッド")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

Height、ベースサイズ、およびベースポジションを調整可能なピラミッド用のSDF 関数を提供する。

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
| **基本サイズ** *浮動小数2* | XおよびYのピラミッドの底辺のサイズ。<br><br><i>既定値： (1, 1)</i> |
| **基本位置** *浮動小数3* | ピラミッドの底面のワールド空間位置です。<br><br><i>既定値： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
