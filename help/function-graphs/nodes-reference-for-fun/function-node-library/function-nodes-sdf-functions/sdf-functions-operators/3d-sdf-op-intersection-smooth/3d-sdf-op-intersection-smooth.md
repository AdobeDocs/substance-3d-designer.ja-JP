---
title: 交差のスムーズ
description: Designer/Substance合成グラフ/ノード合成の参照グラフ/Substanceライブラリ/SDF 関数/演算子/交差のスムーズ
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '116'
ht-degree: 3%
---

# 交差のスムーズ

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![交差点のスムーズアイコン](./3d-sdf-op-intersection-smooth.png "交差点のスムーズ")

**イン：** SDF 関数 >演算子

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

2つのSDF図形に共通の体積を返します。2つの図形が重なり合う場所に作成される体積であり、交差のエッジのスムージングを調整することができます。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **SDF 1** *浮動小数* | 最初のSDFシェイプ。 |
| **SDF 2** *浮動小数* | 2番目のSDFシェイプ。 |
| **Smoothness** *浮動小数* | 2つのSDF形状の交点のエッジのSmoothness。<br><br><i>注：</i>滑らかさの半径が交差する部分にハードエッジが表示されることがあります。<br><br><i>既定： 0</i> |
