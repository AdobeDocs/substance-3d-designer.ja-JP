---
title: 反転
description: Designer/Substance合成グラフ/ノード合成の参照グラフ/Substanceライブラリ/SDF 関数/変形/反転
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '121'
ht-degree: 4%
---

# 反転

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![反転アイコン](./3d-sdf-transform-flip.png "反転")

**イン：** SDF 関数 >変形

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

入力されたSDFシェイプにミラー変形を適用します。<br>選択した軸に対して負のスケールを実行します。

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
| **ミラー軸** *整数3* | 整数3を使用して、目的のミラー軸を設定します。<br>例： (1, 0, 0)はX軸をミラーリングします。<br><br><i>既定： (1, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
