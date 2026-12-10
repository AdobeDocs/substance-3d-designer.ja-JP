---
title: ロック
description: Designer > Substance合成グラフ >ノードリファレンスのSubstance合成グラフ > Node library > SDF 関数 >プリミティブ> Rock
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 2%
---

# ロック

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![岩のアイコン](./3d-sdf-rock.png "岩")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

SDF 関数で構築された、パラメトリックでランダム化可能な岩形のSDF 関数。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| <b>最大 ファセット</b> *整数* | 岩のファセットの最大数（最大32）。<br><br><i>既定値： 8</i> |
| **Smoothness** *浮動小数* | 岩のエッジに適用される丸みを帯びた円弧の半径。<br><br><i>既定： 0</i> |
| **ランダム度** *浮動小数* | 面の方向と中心からの距離をジッターします。<br>その結果、より大きな値を設定すると、岩が小さくなります。<br><br><i>既定値： 0</i> |
| **シード** *浮動小数* | <b>ランダム度</b>パラメーターのシード。<br><br><i>既定： 0</i> |
| **スケール** *浮動小数* | 岩のシェイプのグローバルスケール。<br><b>ランダム度</b>の後、<b>Smoothness</b>の前に適用されました。<br><br><i>既定： 0.5</i> |
| **中央位置** *浮動小数3* | 岩の基点のワールド空間位置。<br><br><i>既定値： (0, 0, 0.5)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><i>既定：変換されていないワールド空間の位置。</i> |
