---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/bitmap.html"
breadcrumb-title: ""
description: ビットマップノードを使用すると、ビットマップイメージを読み込み、Substance合成グラフのテクスチャとして使用できます。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Bitmap
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: ビットマップ
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---

# ビットマップ

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![アトミックノード:ビットマップ](../atomic-nodes.resources/comp_bitmap.png "アトミックノード:ビットマップ"){width="200px"}

<b>イン：</b> アトミックノード

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

[ビットマップリソース](../../../../resources/bitmap-resource/bitmap-resource.md)をグラフに読み込みます。

このノードは、[ビットマップ](../../../../learning-tutorials/essentials/glossary/glossary.md#b)をグラフに読み込むか、[ビットマップペイントツール](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)で使用する新しいビットマップを作成するために使用されます。

このノードを作成するには、いくつかの方法があります。これらすべての方法を実行するには、[リソースのリンクとインポートの違いを理解する必要があります。](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="bitmap.resources/bitmap-tooltip.gif" alt="ビットマップのツールチップ" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

ノードを最初から作成するか、サポートされているフォーマットの[ビットマップ](../../../../learning-tutorials/essentials/glossary/glossary.md#b)をグラフビューにドロップします。

>[!TIP]
>
> 生成または読み込まれた8ビットビットマップは、[2D ビュー](../../../../interface/2d-view/2d-view.md)ドックの[ビットマップペイントツール](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)を使用してペイントできます。

>[!IMPORTANT]
>
> このノードは外部リソースに依存しているため、これらのノードを使用する場合は、いくつかの点に留意する必要があります。
> 
> * ビットマップノードはカラーまたはグレースケールを返すことができますが、リソースがグレースケールビットマップの場合でもデフォルトはカラーです。 この設定は、グラフの性能や複雑さに影響する可能性があるため、必要に応じて常に「グレースケール」の[カラーモード](#parameters)に切り替えてください。
> * ビットマップノードを削除しても、[パッケージ](../../../../learning-tutorials/essentials/glossary/glossary.md#p)の[ビットマップリソース](../../../../resources/bitmap-resource/bitmap-resource.md)は削除されません。[エクスプローラー](../../../../interface/the-explorer-window/the-explorer-window.md)で手動で削除する必要があります。
> * 一方、エクスプローラー内の[ビットマップリソース](../../../../resources/bitmap-resource/bitmap-resource.md)を削除する場合は注意が必要です。キャッシュに保持されるため、そのセッションのグラフ内では引き続き動作しますが、次に[パッケージ](../../../../learning-tutorials/essentials/glossary/glossary.md#p)を読み込んだときに、欠落しているリソースとしてマークされます。
> * Substanceのグラフが[cooked](../../../../learning-tutorials/essentials/glossary/glossary.md#c)の場合、ビットマップの解像度は、元のサイズではなく、グラフ内の解像度で固定されます。 Bitmapノードの&#39;Output size&#39; [基本パラメーター](../../../../learning-tutorials/essentials/glossary/glossary.md#b)で&#39;Absolute&#39; [継承ーメソッド](../../../../learning-tutorials/essentials/glossary/glossary.md#i)が使用されていることと、このノードの後に[変形2D](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md)ノードが&#39;親に相対的&#39; （ホストグラフの解像度）に設定されていることを確認することをお勧めします。


## パラメーター

|  |  |
| --- | --- |
| <b>カラーモード</b><br>ブーリアン | カラーまたはグレースケールで返すノードの出力タイプを指定します。 |
| <b>PKGリソースパス</b><br>文字列 | ノードによって参照されている[ビットマップリソース](../../../../resources/bitmap-resource/bitmap-resource.md)へのパスです。   手動で入力するのではなく、エクスプローラーからリソースをコピーしてパラメーターテキストフィールドに貼り付けるか、[ノード](../../../../interface/the-explorer-window/the-explorer-window.md)からビットマップリソースを直接グラフのビットマップエクスプローラーにドラッグアンドドロップすることをお勧めします。 |
| <b>サイズ変更モード</b><br>整数 | 出力カンバス内のビットマップのサイズを制御します。<ul><li><b>伸縮:</b>ビットマップを伸縮して、カンバス全体に塗りつぶします。</li><li><b>縦横比を維持：</b>元の縦横比を維持しながら、カンバスに合わせて画像を拡大・縮小します。</li><li><b>サイズ変更なし：</b>ビットマップを拡大/縮小しません。 ビットマップがカンバスより大きい場合は、切り抜かれます。</li></ul> |
| <b>メソッドのサイズ変更</b><br>整数 | サイズ変更時のビットマップのフィルタリング方式です。<ul><li><b>滑らか：</b>フィルタリングを適用して、ピクセルとその周辺を補間し、より滑らかで、ぼやけた外観にします。</li><li><b>最も近い：</b>最も近いピクセルの値をそのまま適用し、より鮮明で、エイリアスされた外観を実現します。</li></ul> |
| <b>アラインメント</b><br>整数 | 出力カンバスがビットマップの塗りにならない場合に、ビットマップを配置する方法。<ul><li><b>中央揃え：</b>ビットマップを出力キャンバスの中央に合わせます</li><li><b>左上：</b>ビットマップを出力キャンバスの左上隅に合わせます</li></ul><i>注意：</i> <b>サイズ変更モード</b>が<code>伸縮に設定されている場合、このパラメーターは無視されます</code>. |
| <b>パディングの色</b><br>浮動小数4 | ビットマップが出力全体を覆っていない場合に、空白を埋めるために使用される色です。<br><br><i>注意：</i> <b>サイズ変更モード</b>が<code>伸縮に設定されている場合、このパラメーターは無視されます</code>. |


## 追加機能

### ビットマップペイントツール

ビットマップはDesignerで編集できます。 編集ツールの詳細については、[このセクション](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)を参照してください。

### UDIMコンテキスト

UDIMコンテキストのSubstanceグラフで作業している場合、UDIMテンプレートとして設定されたビットマップリソースを参照するビットマップノードは、現在のUDIM タイルに適したイメージを自動的に選択します。


## 例

<table style="table-layout:fixed">
    <tr style="border: 0;">
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-stretch.png" class="modal-image" alt="サイズ変更モード：伸縮" />
            <i>サイズ変更モード：伸縮</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-keep-aspect-ratio.png" class="modal-image" alt="サイズ変更モード：縦横比を維持" />
            <i>サイズ変更モード：縦横比を維持</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-no-resize.png" class="modal-image" alt="サイズ変更モード:サイズ変更なし" />
            <i>サイズ変更モード:サイズ変更なし</i>
        </td>
    </tr>
</table>
