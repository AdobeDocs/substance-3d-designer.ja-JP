---
title: らせん（約）
description: Designer/Substance合成グラフ/ノード合成の参照Substance合成グラフ/Node library/SDF 関数/プリミティブ/らせん（約）
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '212'
ht-degree: 1%
---

# らせん（約）

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![らせん（約） アイコン](./3d-sdf-helix.png "らせん（約）")

**イン：** SDF 関数 >プリミティブ

</td>
<td width="70%" style="border: 0;" valign="top">

## 説明

ヘリックスの近似値のSDF 関数です。ヘリックスは、軸の上向きのカーブに沿って巻かれたカーブに沿って円をスイープすることによって形成されたシェイプです。<br><br><i>注：</i>このSDF 関数は近似値なので、レンダリング時に斑点が表示される場合があります。

</td>
</tr>
</table>

>[!INFO]
> 
> SDF 関数に関する概念やワークフローについて詳しくは、専用ページ（[SDF 関数の操作](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)）を参照してください

## 入力

| 名前 | 説明 |
| :--- | :--- |
| **主半径** *浮動小数* | 軸からの曲がり曲線の間隔です。<br><br><i>既定値： 0.4</i> |
| **マイナー半径** *浮動小数* | らせんのサーフェスを形成するために曲線に沿ってスイープされる円の半径。<br><br><i>既定： 0.1</i> |
| **Height** *浮動小数* | らせんのZアップHeight。<br><br><i>既定： 0.5</i> |
| **Windings** *浮動小数* | 0.5.<br>ステップでカーブが軸の周りを完全に巻く回数、つまり、らせんが0.5のHeight内で回転する回数。<br><br><i>既定値： 4</i> |
| **中央位置** *浮動小数3* | らせんの基点のワールド空間位置。<br><br><i>既定値： (0, 0, 0)</i> |
| **P** *浮動小数3* | ワールド空間の位置。 この入力を使用して、<b>Offset P</b>および<b>Rotate P</b>ノードを使用する他の変換を適用します。<br><br><i>既定：変換されていないワールド空間の位置。</i> |
