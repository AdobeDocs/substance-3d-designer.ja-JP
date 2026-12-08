---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/resources/importing-linking-and-new-resources.html"
breadcrumb-title: ""
description: マテリアルプロジェクト用に、Substance 3D Designerでリソースを読み込み、リンクし、新しいリソースを作成する方法について説明します。
helpx_creative_field: ""
helpx_description: Designer > Resources > Importing, linking and new resources
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 新しいリソースの読み込み、リンクおよび追加
user-guide-description: ""
user-guide-title: ""
source-git-commit: 69c74526c4f4c672e998f67d950ec2a63ada08ae
workflow-type: tm+mt
source-wordcount: '643'
ht-degree: 1%
---

# 新しいリソースの読み込み、リンクおよび追加

Designerでは、プロジェクトで使用するリソースを取り込んだり作成したりするための3つのモードをサポートしています。

すべてのメソッドは、エクスプローラー内のパッケージまたはフォルダーアイテムのコンテキストメニューからアクセスできます。

[サポートされているリソース](../resources.md#resource-types)をパッケージにドロップして、インポート処理を開始することもできます。
リソースをインポートできる場合は、インポートモードを選択するように求められます。 そうでない場合、リソースはリンクされます。

サポートされていないリソースまたは[抽出](#extracted-resources)をサポートしていないファイルは、[汎用リソース](../resources.md#resource-types)としてリンクされています。


## 新しいリソース

新しいリソースを作成すると、パッケージ内のリソースが最初から作成されます。

これには、ビットマップ、ベクターグラフィック、3D シーンリソースが含まれます。 新しいリソースがパッケージに作成され、Designerで編集できるようになります。

作成されたビットマップとベクターグラフィックは、読み込まれたリソースと同様に機能します。 ビットマップの場合、Designerはパッケージの横の`<package_name>.resources`にファイルを作成します。

3D シーンリソースは、`Scene > Create 3D resource from current scene`アクションを使用して3D ビューから作成できます。\
このリソースは、3D シーンやテクスチャなどの外部ファイルを参照するシーンの説明として、パッケージデータにのみ存在します。


## 読み込んだリソース

リソースをインポートすると、ソースファイルは`<package_name>.resources`フォルダー（ビットマップ）内のSBSファイルの横にコピーされるか、パッケージデータ(ベクターグラフィック)に直接シリアル化されます。
コピーはパッケージ内のリソースとして使用されます。

読み込まれたビットマップは、Designerで2D ビュー内の[ビットマップペイントツール](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)を使用して編集できます。 [ベクター編集ツール](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)を使用して読み込んだSVGファイルでも同様です。

インポートされたリソースは、元のソースファイルに&#x200B;**リンクされていません**。ソースファイルへの変更は、インポートされたコピーに引き継がれません。

[AxF ファイル](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)の場合、プロセスはもう少し複雑です。SubstanceグラフとビットマップリソースはAxFパッケージから作成されます。 ただし、これらはすべて、それぞれのエディター（グラフビューまたは2D ビュー）で引き続き編集できます。

>[!WARNING]
>
> 新しいパッケージの場合、インポートされたリソースと新しいリソースは、パッケージを保存するまでディスクに保存されません。 それまでは、すべてが一時的な場所に住んでおり、Designerが閉じられると失われます。


## リンクされたリソース

リソースをリンクすると、Designerはディスク上の元の場所にあるソースファイルを参照します。 このソースファイルは&#x200B;**読み取り専用**&#x200B;で、リソースの鍵のアイコンで示されます。

リンクされたリソースは、**ソースファイルと同期**&#x200B;されます。ソースファイルが変更されると、Designerは自動的にリロードし、パッケージ内のリソースを更新します。

したがって、edited in Photoshopのビットマップ、Illustratorで編集中のベクターグラフィック、または3Dアプリケーションで編集中の3D シーンは、パッケージにリンクでき、ソースファイルが保存されるたびに、Designerで自動更新されます。


## 抽出されたリソース

一部のファイルはDesignerに読み込むことができ、その内容はパッケージで使用できるリソースに抽出されます。

次のようなものがあります。

* [Photoshopファイル(PSD)](../../resources/psd-resource/psd-resource.md):レイヤーからのビットマップリソース。
* [Illustratorファイル(AI)](../../resources/ai-artboard-resource/ai-artboard-resource.md):アートボードからのビットマップリソース。
* [AxF ファイル](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md): Substance グラフと、マテリアルデータおよびテクスチャからのビットマップリソース。


## リソースの削除

パッケージからリソースを削除するときに、**項目の削除の確認**&#x200B;ダイアログが表示されます。 [グラフ](../../compositing-graphs/substance-compositing-graphs.md)で使用されている[リソース](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)および[ビットマップグラフインスタンス](../../resources/bitmap-resource/bitmap-resource.md)など、削除中のアイテムが他のリソース&#x200B;*で*&#x200B;参照されている場合、ダイアログにこれらのアイテムの&#x200B;*警告と一覧*&#x200B;が表示されます。

>[!WARNING]
>
> Designerは、*現在読み込まれていない*&#x200B;他のパッケージ内のリソースへの参照を追跡できません。
>
> したがって、リソースの削除に注意し、他のパッケージの依存関係を壊さないように対処することをお勧めします。
> これらのアクションには、削除前にこれらのリソースの&#x200B;*すべての使用を削除*&#x200B;することが含まれます。

![&#39;使用中のリソースが削除されました&#39;警告](importing-linking-and-new-resources.resources/confirm-item-removal.png "&#39;使用中のリソースが削除されました&#39;警告"){width="512px" align="center" zoomable="yes"}
