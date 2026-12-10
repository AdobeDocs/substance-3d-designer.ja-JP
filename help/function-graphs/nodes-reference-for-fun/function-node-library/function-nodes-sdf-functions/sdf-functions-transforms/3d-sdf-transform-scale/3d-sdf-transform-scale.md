---
title: 拡大・縮小
description: Designer/Substance合成グラフ/ノード合成の参照グラフ/Substanceライブラリ/SDF 関数/変形/スケール
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '130'
ht-degree: 4%
---

# スケール

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![スケールアイコン](./3d-sdf-transform-scale.png "スケール")

**イン：** SDF 関数 >変形

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

SDFシェイプを均一に尺度変更します。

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
| **スケール** *浮動小数* | 均一スケール係数。<br><br><i>既定： 1</i> |
| **ピボットの位置** *浮動小数3* | SDFシェイプのローカル基点のワールド空間位置。(0, 0, 0)は、基点をSDFシェイプの中心に配置します。 <br>スケールの原点を定義します。<br><br><i>既定： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
