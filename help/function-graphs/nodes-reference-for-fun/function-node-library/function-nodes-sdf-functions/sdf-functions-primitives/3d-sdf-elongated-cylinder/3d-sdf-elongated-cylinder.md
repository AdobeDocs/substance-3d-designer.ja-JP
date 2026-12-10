---
title: 細長い円柱
description: Designer > Substance合成グラフ >ノードリファレンスのSubstance合成グラフ > Node library > SDF 関数 >プリミティブ> Relong cylinder
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '198'
ht-degree: 2%
---

# 細長い円柱

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![細長い円柱のアイコン](./3d-sdf-elongated-cylinder.png "細長い円柱")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

長さ、半径、エッジの丸みを調整できる細長い円柱のSDF 関数。<br>細長い円柱は2つの円柱をブリッジした結果です。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **Height** *浮動小数* | 開始シリンダと終了シリンダの両方のベースからのZアップHeight。<br><br><i>既定値： 0.5</i> |
| **半径** *浮動小数* | 開始シリンダと終了シリンダの両方の半径です。<br><br><i>既定値： 0.5</i> |
| **丸め** *浮動小数* | 細長い円柱のエッジに適用される丸みを帯びた円弧の半径です。<br><br><i>注： </i>丸みを帯びた半径が交差する部分にハードエッジが表示される場合があります。<br><br><i>既定： 0</i> |
| **中央位置** *浮動小数3* | 細長い円柱の基点のワールド空間位置です。<br><br><i>既定値： (0, 0, 0)</i> |
| **伸び距離** *浮動小数* | 開始円柱が伸びる距離です。<br>つまり、開始円柱と終了円柱の中心間の距離です。<br><br><i>既定値： 0.5</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
