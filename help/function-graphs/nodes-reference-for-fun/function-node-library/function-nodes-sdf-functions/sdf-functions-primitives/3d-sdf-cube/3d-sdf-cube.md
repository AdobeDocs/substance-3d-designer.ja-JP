---
title: 立方体
description: Designer > Substance合成グラフ >ノードリファレンスのSubstance合成グラフ >ノードライブラリ> SDF 関数 >プリミティブ>キューブ
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '173'
ht-degree: 3%
---

# 立方体

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![キューブアイコン](./3d-sdf-cube.png "キューブ")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

XYZサイズを調整したり、エッジを丸めたりできる立方体のSDF 関数です。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **サイズ** *浮動小数3* | X、Y、およびZ上のキューブのサイズ。<br><br><i>既定： (1, 1, 1)</i> |
| **丸め** *浮動小数* | キューブのエッジに適用される丸みを帯びた円弧の半径です。<br><br><i>注： </i>丸みの半径が交差する部分にハードエッジが表示される場合があります。<br><br><i>既定： 0</i> |
| **ピボットの位置 （ローカル）** *浮動小数3* | キューブのローカルピボットのワールド空間位置です。(0, 0, 0)は、ピボットをキューブの中心に配置します。<br><br><i>既定値： (0, 0, -0.5)</i> |
| **中央位置** *浮動小数3* | キューブの基点のワールド空間位置です。<br><br><i>既定値： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
