---
title: カプセル
description: Designer > Substance合成グラフ >ノードリファレンスのSubstance合成グラフ >ノードライブラリ> SDF 関数 >プリミティブ> カプセル
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 3%
---

# カプセル

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![カプセルアイコン](./3d-sdf-capsule.png "カプセル")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

長さと半径を調整できるカプセル用のSDF 関数。<br>カプセルは2つの球をブリッジした結果です。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **開始** *浮動小数3* | 開始球の位置。<br><br><i>既定： (0, 0, 0)</i> |
| **終了** *浮動小数3* | 終了球の位置。<br><br><i>既定： (0, 0, 1)</i> |
| **半径** *浮動小数* | 開始球と終了球の両方の半径。<br><br><i>既定値： 0.25</i> |
| <b>ヒントで開始/終了</b> *ブーリアン* | <b>開始</b>位置と<b>終了</b>位置を球の端に合わせるかどうかを制御します。<br>つまり、カプセルのHeightに球の半径を含めるかどうかを制御します。<br><br><i>既定値： False</i> |
| **中央位置** *浮動小数3* | カプセルの基点のワールド空間位置。<br><br><i>既定値： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
