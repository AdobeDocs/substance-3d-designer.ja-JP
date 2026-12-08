---
title: 平面
description: Designer > Substance合成グラフ >ノードリファレンスのSubstance合成グラフ >ノードライブラリ> SDF 関数 >プリミティブ>プレーン
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '156'
ht-degree: 3%
---

# 平面

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![平面アイコン](./3d-sdf-plane.png "平面")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

方向、位置、サイズを調整できる平面のSDF 関数です。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **通常** *浮動小数3* | 平面の方向を制御する平面のワールド空間法線ベクトル。<br>ベクトルが正規化されています。<br><br><i>既定値： (0, 0, 1)</i> |
| **サイズ** *浮動小数2* | X方向とY方向の平面のサイズ。<br><br><i>既定： (1, 1)</i> |
| **Thickness** *浮動小数* | すべての方向に適用される平面のThickness。<br>Thicknessを上げると平面が丸められます。<br><br><i>既定値： 0</i> |
| **中央位置** *浮動小数3* | 平面の基点のワールド空間位置。<br><br><i>既定値： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
