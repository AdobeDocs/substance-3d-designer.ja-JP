---
title: オフセット
description: Designer/Substance合成グラフ/ノード合成の参照グラフ/Substanceライブラリ/SDF 関数/変形/オフセット
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 5%
---

# オフセット

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![オフセットアイコン](./3d-sdf-transform-offset.png "オフセット")

**イン：** SDF 関数 >変形

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

ベクトルに沿ってSDFシェイプをオフセットします。

</td>
</tr>
</table>

| 名前 | 説明 |
| :--- | :--- |
| **SDF** *浮動小数* | 入力されたSDFシェイプ。 |
| **オフセット** *浮動小数3* | SDFシェイプがX、Y、Z方向にオフセットされる距離。<br><br><i>既定： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
