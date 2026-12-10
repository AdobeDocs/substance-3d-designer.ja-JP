---
title: ユニオン面取り
description: Designer > Substance合成グラフ >ノード合成のノードリファレンスグラフ > Substanceライブラリ> SDF 関数 >演算子>ユニオン面取り
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 3%
---

# ユニオン面取り

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ユニオン面取りアイコン](./3d-sdf-op-union-chamfer.png "ユニオン面取り")

**イン：** SDF 関数 >演算子

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

2つのSDF図形の追加された体積を返します。この値には、交差のエッジに沿って調整できる半径の追加の体積が含まれます。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| <b>SDF 1</b> *浮動小数* | 最初のSDFシェイプ。 |
| <b>SDF 2</b> *浮動小数* | 2番目のSDFシェイプ。 |
| **半径** *浮動小数* | シェイプの交差のエッジに沿って追加されたボリュームの半径。<br><br><i>既定： 0</i> |
