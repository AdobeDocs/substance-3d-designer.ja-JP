---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/channel-shuffle.html"
breadcrumb-title: ""
description: チャンネルシャッフルノードを使用して、カラーエフェクトを作成したりチャンネルを入れ替えたりするためのテクスチャでカラーチャンネルを並べ替えます。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Channels shuffle
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: チャンネルシャッフル
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '267'
ht-degree: 7%
---

# チャンネルシャッフル

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![アトミックノード: チャンネルシャッフル](../atomic-nodes.resources/comp_shuffle.png "アトミックノード: チャンネルシャッフル"){width="200px"}

<b>イン：</b> アトミックノード

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

1 つまたは 2 つの入力画像のカラーチャンネルを出力画像に再配置します。

つまり、2つの入力を受け取り、赤、緑、青、アルファチャンネルのいずれかが入れ替えられるか、または入力からチャンネルのいずれかにセットされている出力を返すことができます。

基本的には、RGBチャンネルをパックしたり、可能な方法で入れ替えたりすることができます。 グレースケール入力は、カラー（赤、緑、青、Alpha）と同様に扱われ、すべて同じ値を返します。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="channel-shuffle.resources/channels-shuffle-tooltip.gif" alt="チャンネルシャッフルツールヒント" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

チャンネルシャッフルには基本的なオプションがありますが、チャンネルパッキングまたは取り消しおよび設定アルファチャンネルのほとんどの場合は、[RGBAマージ](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/rgba-merge/rgba-merge.md)、[RGBAスプリット](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/rgba-split/rgba-split.md)、[Alphaの結合](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-merge/alpha-merge.md)および[Alphaの分割](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md)を使用する方が簡単です。 これらは、複数のパラメーターを変更したり、後でグレースケールに変換したりする必要のないデフォルトのアクションを実行するように設定されています。 より高度なバージョンと、より多くの描画オプションをお探しの場合は、[チャンネルミキサー](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/channel-mixer/channel-mixer.md)をご覧ください。



## パラメーター

|  |  |
| --- | --- |
| <b>レッドチャンネル</b> *整数* | 出力画像の赤チャンネルに挿入するソースチャンネルを選択します。 |
| <b>グリーンチャンネル</b> *整数* | 出力画像のグリーンチャンネルに挿入するソースチャンネルを選択します。 |
| <b>ブルーチャンネル</b> *整数* | 出力画像の青チャンネルに挿入するソースチャンネルを選択します。 |
| <b>アルファチャンネル</b> *整数* | 出力画像のアルファチャンネルに挿入するソースチャンネルを選択します。 |

## 入力コネクター

|  |  |
| --- | --- |
| <b>入力1</b> *カラー/グレースケール*&#x200B;プライマリ | プライマリ入力画像。 |
| <b>入力2</b> *カラー/グレースケール* | 二次入力画像 |


## 例

*近日公開。*
