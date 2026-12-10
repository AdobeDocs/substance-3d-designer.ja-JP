---
title: 円柱
description: Designer > Substance合成グラフ >ノードリファレンスのSubstance合成グラフ > Node library > SDF 関数 >プリミティブ>シリンダ
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 3%
---

# 円柱

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![円柱アイコン](./3d-sdf-cylinder.png "円柱")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

調整可能なHeight、半径、およびエッジの丸みのシリンダ用のSDF 関数。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **Height** *浮動小数* | 円柱の底からのZ-upHeight。<br><br><i>既定値： 1</i> |
| **半径** *浮動小数* | 円柱の半径。<br><br><i>既定： 0.5</i> |
| **丸め** *浮動小数* | 円柱のエッジに適用された丸みを帯びた円弧の半径です。<br><br><i>注： </i>丸みの半径が交差する部分にハードエッジが表示される場合があります。<br><br><i>既定： 0</i> |
| **ピボットの位置 （ローカル）** *浮動小数3* | 円柱のローカル基点のワールド空間位置です。(0, 0, 0)は、基点を円柱の中心に配置します。<br><br><i>既定値： (0, 0, -0.5)</i> |
| **中央位置** *浮動小数3* | 円柱の基点のワールド空間位置。<br><br><i>既定値： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
