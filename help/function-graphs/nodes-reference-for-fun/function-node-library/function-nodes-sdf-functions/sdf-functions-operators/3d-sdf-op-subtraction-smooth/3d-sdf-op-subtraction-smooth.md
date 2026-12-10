---
title: '減算スムーズ '
description: 'Designer/Substance合成グラフ/ノード合成の参照グラフ/Substanceライブラリ/SDF 関数/演算子/減算の滑らかさ '
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '118'
ht-degree: 3%
---

# 減算スムーズ

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![減算スムーズアイコン](./3d-sdf-op-subtraction-smooth.png "減算スムーズ")

**イン：** SDF 関数 >演算子

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

SDF 2の交差に適用される調整可能なスムージングを使用して、SDF 1の形状の体積をSDF 2の形状から差し引きます。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| <b>SDF 1</b> *浮動小数* | から差し引かれるSDFシェイプ。 |
| <b>SDF 2</b> *浮動小数* | SDF 1形状から差し引かれるSDF形状。 |
| **Smoothness** *浮動小数* | 2つの図形の交差に適用されたスムージングです。<br><br><i>注： </i>滑らかさの半径が交差する部分に、はっきりしたエッジが表示される場合があります。 |
