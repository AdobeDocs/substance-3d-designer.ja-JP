---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/control-nodes.html"
breadcrumb-title: ""
description: フローおよび実行ロジックを制御するためのSubstance 3D Designer関数グラフのアクセス制御ノード。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Control
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: コントロール
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '502'
ht-degree: 1%
---

# 制御ノード

このページでは、*実行のフロー*&#x200B;を制御する[関数グラフ](../../../../function-graphs/the-function-graph/the-function-graph.md)のノードについて説明します。

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![If...Elseノード](../../../../assets/IfElse_Node.jpg "If...Elseノード")

</td>
<td width="75%" style="border: 0;" valign="top">

## If...Else

プログラミング言語と同様に、If...Elseノードでは、事前に定義された条件に従って結果をフィルタリングできます。

</td>
</tr>
</table>

このノードを[論理ノード](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md)および[比較ノード](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/comparison-nodes/comparison-nodes.md)と組み合わせて使用すると、チェックする条件の構築に役立ちます。

+++ 入力コネクター

**条件** *ブーリアン*\
ノードの出力を制御する条件。

**If** *変数の種類*\
**Condition**&#x200B;が&#x200B;*True*&#x200B;の場合にノードによって出力される値です。

**Else** *変数型*\
**Condition**&#x200B;が&#x200B;*False*&#x200B;の場合にノードによって出力される値です。

+++

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![シーケンスノード](../../../../assets/Sequence_Node.jpg "シーケンスノード")

</td>
<td width="75%" style="border: 0;" valign="top">

## 順番

グラフの一部が他の部分の前に計算されるようにします。

</td>
</tr>
</table>

これは、作成、読み取り、更新される変数の状態を制御するために重要です。

シーケンスノードの詳細については、このドキュメントの[Using the Set/Sequence nodes](../../../../function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence/using-the-set-sequence-nodes.md)ページを参照してください。

+++ 入力コネクター

**In** *変数型*\
最初に計算されるグラフの部分

**最後** *変数の型*\
最後に計算されるグラフの部分

+++

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![ループノード中](../../../../assets/WhileLoop-Node.jpg "ループノード中")

</td>
<td width="75%" style="border: 0;" valign="top">

## While ループ

**Init**&#x200B;分岐を1回実行し、**Exit Cond.**&#x200B;に対して繰り返し実行します。 **本体をループ**&#x200B;する操作は、**Exit Cond.**&#x200B;まで実行されます。 branchは&#x200B;*True*&#x200B;を返します。

ループが完了すると、**ループ本文**&#x200B;の最後の反復の結果が出力されます。

</td>
</tr>
</table>

ループは暗黙的な最大反復数を持ち、-1に設定することで無効にできます。

変数は反復間で値を保持し、終了条件（終了条件）でアクセスできます。\
つまり、必要なループ数を制御するために、反復ごとにインデックス値を追加し、終了条件でその値をチェックできます。

>[!IMPORTANT]
>
> **Exit Cond.**&#x200B;に接続されているノード および&#x200B;**ループ本体**&#x200B;の分岐は、グラフの他の分岐に接続できません。

+++ 入力コネクター

**初期化** *変数の型*\
最初のグラフの前に計算される反復の部分、つまりループの開始。

**続行を終了** *ブーリアン*\
ループを停止するためにtrueとなる必要がある条件。 反復ごとに再計算されます。\
*注意：*&#x200B;反復の最大数は、引き続き&#x200B;**最大反復数**&#x200B;パラメーターに制限されています。

**ループ本文** *変数の種類*\
ループから得られるグラフ。 反復ごとに再計算されます。

+++

+++ パラメーター

**最大 反復** *整数*\
ノードによって実行される反復の最大数です。\
この最大数に達するか、終了条件がtrueになったときに、次のいずれかの条件が最初に満たされると、ノードの反復が停止します。\
この最大値は、値を&#x200B;*-1*&#x200B;に設定することで無効にできます。 この時点で、終了条件でのみ反復を停止できます。

&#39;Maxを設定しています。 反復の–1を指定すると、トラッキングとアップデートのカウンタが1つ少なくなるため、小さなループでパフォーマンスが向上します。

ただし、**無限ループ**&#x200B;を生成してDesignerが応答しなくなる可能性があるため、ノードの構成には注意してください。

+++
