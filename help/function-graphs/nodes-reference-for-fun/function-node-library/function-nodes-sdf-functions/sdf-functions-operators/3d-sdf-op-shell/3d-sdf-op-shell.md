---
title: シェル
description: Designer/Substance合成グラフ/ノード合成の参照グラフ/Substanceライブラリ/SDF 関数/演算子/シェル
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 6%
---

# シェル

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![シェルアイコン](./3d-sdf-op-shell.png "シェル")

**イン：** SDF 関数 >演算子

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

作成されるエンベロープのThicknessを調整して、SDFシェイプを中空にします。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :-- | :-- |
| **SDF** *浮動小数* | 入力されたSDFシェイプ。 |
| **Thickness** *浮動小数* | シェルのThicknessは、内側と外側の両方に適用されます。<br>Thicknessを上げると、シェルが丸められます。<br><br><i>既定値： 0.02</i> |
