---
title: 対称
description: Designer/Substance合成グラフ/ノード合成の参照グラフ/Substanceライブラリ/SDF 関数/演算子/対称
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '184'
ht-degree: 3%
---

# 対称

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![対称アイコン](./3d-sdf-op-symmetry.png "対称")

**イン：** SDF 関数 >演算子

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

対称面を横切るSDFシェイプをフリップして複製し、基本のSDFシェイプとその複製の和を返します。<br>対称は、すべての軸に同時に適用できます。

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
| **ミラー面の位置** *浮動小数3* | ミラー平面の中心のワールド空間位置。<br>対称が複数の軸に適用されている場合、この位置はすべてのミラー面で共有されます。<br><br><i>既定： (0, 0, 0)</i> |
| **ミラー軸** *整数3* | 必要なミラー軸を設定します。<br><br>例： (1, 0, 0)は、X 軸に対称を適用します。<br><br><i>既定： (1, 0, 0)</i> |
| **軸を反転** *整数3* | 反転する軸を設定します。<br><br>例： (1, 0, 0) X軸の対称方向を反転します。<br><br><i>既定： (0, 0, 0)</i> |
| **事前オフセット** *浮動小数3* | 対称演算子を適用する前にシェイプに適用されるX、Y、Z軸上のオフセット。 |
