---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/get-nodes.html"
breadcrumb-title: ""
description: Substance 3D Designer関数グラフのGetノードにアクセスして、変数値とデータを取得します。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Variables
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 変数
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 1%
---

# 変数

変数は、後で取得(**Get**)または変更(**Set**)するために&#x200B;**値**&#x200B;を保存する方法です。

![Substance関数のグラフ- floatを取得](get-nodes.resources/assign-getfloat.gif "Substance関数のグラフ- floatを取得"){width="80%" zoomable="yes" align="center"}

Getノードの基本的な機能は、ダイナミック変数をグラブし、それをGet Nodesの出力から返して関数で使用することです。 これらのGetノードは、[入力パラメーターパラメーター](../../../../compositing-graphs/graph-parameters/graph-parameters.md)と[グラフー関数](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)で定義されたパラメーター間のリンクを形成します。

Getノードを使用するたびに、ドロップダウンメニューから使用可能な値を選択する必要があります。 Get nodesは&#x200B;**対応する型の値**&#x200B;を取得します。 つまり、Getノードのメニューには有効なオプションのみが表示され、無効なオプションを選択することはできません。 変数を使用できない場合は、型の不一致が発生しています

**組み込み変数**&#x200B;が多数あります。自分で宣言できない定義済みの特殊変数です。 これらは非常に重要であり、その下のノードでは、使用可能なシステム変数がリストされています。

パラメーターが[表示](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)の場合、正しい型のGetノードのみを含むパラメーター関数をパラメーターに適用することになります。


## Get

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Get float2 – アイコン](get-nodes.resources/fn_variables_getfloat2.png "Get float2 – アイコン"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

これらのノードでは、現在のスコープ&#x200B;*に*&#x200B;存在する変数の値を取得できます。

取得される変数の名前は、プロパティドックで設定します。

</td>
</tr>
</table>

注意が必要な制限事項を「取得」ノードで確認してください。

* **型が**&#x200B;であるため、変数がノードと同じ型の値を保持していることを確認する必要があります。 型の不一致がコンソールで報告されます。
* **現在のスコープに変数**&#x200B;が存在するかどうかは確認されません。 見つからない変数は、コンソールに報告されます。
* シーケンスなどの制御フローノードを使用する複雑な関数では、**変数の設定および取得の順序**&#x200B;に注意してください。 Designerが「Get before Set」のケースを検出すると、コンソールに報告されます。

>[!NOTE]
>
> いくつかの&#39;Get&#39;ノードは、現在のコンテキストに応じて既存の値にアクセスするための組み込み変数を提供します。例えば、ピクセルプロセッサー内の現在のピクセル位置、ノードの現在のタイリングモードなどです。
> 
> すべての組み込み変数は、[この専用ページ](../../../../function-graphs/variables/system-variables/system-variables.md)に一覧表示されます。

### ノードの取得

+++ 浮動小数

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![フロートの取得 – アイコン](get-nodes.resources/fn_variables_getfloat.png "フロートの取得 – アイコン"){width="200px"}\
**浮動小数の取得**

</td>
<td width="25%" style="border: 0;" valign="top">

![Get float2 – アイコン](get-nodes.resources/fn_variables_getfloat2.png "Get float2 – アイコン"){width="200px"}\
**浮動小数の取得**

</td>
<td width="25%" style="border: 0;" valign="top">


![Get float3 – アイコン](get-nodes.resources/fn_variables_getfloat3.png "Get float3 – アイコン"){width="200px"}\
**浮動小数の取得**

</td>
<td width="25%" style="border: 0;" valign="top">

![Get float4 – アイコン](get-nodes.resources/fn_variables_getfloat4.png "Get float4 – アイコン"){width="200px"}\
**浮動小数の取得**

</td>
</tr>
</table>

+++

+++ 整数

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![整数を取得 – アイコン](get-nodes.resources/fn_variables_getint.png "整数を取得 – アイコン"){width="200px"}
**整数を取得**

</td>
<td width="25%" style="border: 0;" valign="top">

![整数2の取得 – アイコン](get-nodes.resources/fn_variables_getint2.png "整数2の取得 – アイコン"){width="200px"}\
**整数の取得**

</td>
<td width="25%" style="border: 0;" valign="top">

![整数3の取得 – アイコン](get-nodes.resources/fn_variables_getint3.png "整数3の取得 – アイコン"){width="200px"}\
**整数の取得**

</td>
<td width="25%" style="border: 0;" valign="top">

![整数4の取得 – アイコン](get-nodes.resources/fn_variables_getint4.png "整数4の取得 – アイコン"){width="200px"}\
**整数の取得**

</td>
</tr>
</table>

+++

+++ その他

<table style="border: 0; table-layout: fixed">
<tr style="border: 0">
<td width="25%" style="border: 0;" valign="top">

![ブール値を取得 – アイコン](get-nodes.resources/fn_variables_getboolean.png "ブール値を取得 – アイコン"){width="200px"}\
**ブーリアンの取得**

</td>
<td width="25%" style="border: 0;" valign="top">

![文字列の取得 – アイコン](get-nodes.resources/fn_variables_getstring.png "文字列の取得 – アイコン"){width="200px"}\
**文字列の取得**

</td>

<td width="25%" style="border: 0;" valign="top">
</td>
<td width="25%" style="border: 0;" valign="top">
</td>
</tr>
</table>

+++

## 設定

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![設定：ノードアイコン](get-nodes.resources/fn_variables_set.png "設定：ノードアイコン"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

説明はまだ利用できません。

</td>
</tr>
</table>

## 定義済み

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![定義：ノードアイコン](get-nodes.resources/fn_variables_isdefined.png "定義：ノードアイコン"){width="200px"}

</td>
<td width="75%" style="border: 0;" valign="top">

説明はまだ利用できません。

</td>
</tr>
</table>
