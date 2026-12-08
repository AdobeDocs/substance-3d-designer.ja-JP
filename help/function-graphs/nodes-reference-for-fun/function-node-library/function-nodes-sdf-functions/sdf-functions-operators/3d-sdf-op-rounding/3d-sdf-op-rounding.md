---
title: 丸め
description: Designer/Substance合成グラフ/ノード合成の参照Substance合成グラフ/ノード・ライブラリ/SDF 関数/演算子/丸め
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '87'
ht-degree: 4%
---

# 丸め

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![丸めアイコン](./3d-sdf-op-rounding.png "丸め")

**イン：** SDF 関数 >演算子

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

SDFシェイプを拡張して膨張させ、ハードエッジを滑らかにします。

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
| **半径** *浮動小数* | 図形のエッジに適用される丸みを帯びた円弧の半径です。<br><br><i>注： </i>丸みの半径が交差する部分にハードエッジが表示される場合があります。<br><br><i>既定： 0.05</i> |
