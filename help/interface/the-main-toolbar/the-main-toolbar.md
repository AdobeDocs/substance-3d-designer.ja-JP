---
helpx_url: "https://helpx.adobe.com/jp/substance-3d-designer/interface/the-main-toolbar.html"
breadcrumb-title: ""
description: Substance 3D Designerのメインツールバーについて説明します。このメインツールバーから、一般的なワークフローのツールやコマンドにアクセスできます。
helpx_creative_field: ""
helpx_description: Designer > Interface > Main toolbar
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: メインツールバー
user-guide-description: ""
user-guide-title: ""
source-git-commit: dc5c3de1463b822490c6c4270642b7f6fcbbafd3
workflow-type: tm+mt
source-wordcount: '876'
ht-degree: 3%
---

# メインツールバー

![interface-main-toolbar.png](the-main-toolbar.resources/interface-main-toolbar.png)

メインウィンドウの上部にあるDesignerのメインツールバーは、メインメニューとクイックアクセスボタンの2つの部分で構成されています。 すべてのクイックアクセスボタン機能には、**ファイル**&#x200B;および&#x200B;**編集**&#x200B;メニューからもアクセスできます。

>[!NOTE]
>
> *macOS*&#x200B;で、メインメニューがmacOSのメニューバーに移動します。


## クイックアクセスボタン

| アイコン | アクション | 説明 |
|:--|:--|:--|
| ![](the-main-toolbar.resources/newsubstance.png) | **新しいグラフ** | [新しいグラフ](../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md)ウィンドウを開きます。 |
| ![](the-main-toolbar.resources/open.png) | **開く** | 既存の[Substanceパッケージ(.SBS、.SBSAR、.SBSASM)](../../before-you-start/overview/overview.md)を開きます。 |
| ![](the-main-toolbar.resources/saveall.png) | **すべて保存** | [エクスプローラー](../../interface/the-explorer-window/the-explorer-window.md)に一覧表示されているすべてのパッケージを保存します。 |
| ![](the-main-toolbar.resources/undo.png) | **取り消し** | 直前の操作を元に戻します。 |
| ![](the-main-toolbar.resources/redo.png) | **やり直し** | 最後に取り消した操作をやり直します。 |

## ファイル

| アクション | 説明 |
|:--|:--|
| **新規** | サブメニューを開いて、グラフまたはパッケージを作成します。 <ul><li><b>新しいグラフ:</b>では、新しい<a href="../../compositing-graphs/substance-compositing-graphs.md">Substanceグラフ</a>を設定できる<a href="../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md">新しいグラフ</a>ウィンドウが表示されます</li><li><b>新しいSubstance関数グラフ:</b> <a href="../../function-graphs/function-graphs.md">関数グラフ</a>を使用して新しいパッケージを作成します</li><li><b>空：</b>空のパッケージを作成します。</li></ul> |
| **開く** | 既存の[Substanceパッケージ(.SBS、.SBSAR、.SBSASM)](../../before-you-start/overview/overview.md)を開きます。 |
| **最近のパッケージ** | 最近開いたパッケージの一覧を表示します。 エントリをクリックして開きます。 |
| **最後のセッションパッケージを開く** | 最後のセッションが終了したとき、または終了したときに開いていたすべてのパッケージを開きます。 |
| **すべて保存** | 開いているすべてのパッケージ（バックグラウンドでロードされたパッケージを含む）を保存します。 |
| **すべて閉じる** | 開いているすべてのパッケージを閉じます。 |
| **リソースの再読み込み** | Designerで、[ビットマップ、SVGデータを含むすべてのリソース](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)を強制的に再読み込みします。 |
| **終了** | Substance 3D Designerを閉じます。 |

## 編集

| アクション | 説明 |
|:--|:--|
| **取り消し** | 最後の操作を元に戻します。 |
| **やり直し** | 最後に取り消した操作をやり直します。 |
| **環境設定** | [環境設定](../preferences-window/preferences-window.md)を開きます。 |

## ツール

| アクション | 説明 |
|:--|:--|
| **レンダリングを取り消す** | エンジンの現在の処理を停止します。 不要で負荷の高い操作を中止する場合に使用します。 |
| **エンジンの中断** | エンジンを一時停止します。 これにより、複雑な[グラフ](../../compositing-graphs/substance-compositing-graphs.md)の編集を高速化できます。 |
| **エンジンの切り替え** | レンダリングエンジンを選択するためのウィンドウを開きます。 次のオプションがあります。<ul><li><b>GPU エンジン:</b> DirectX (Windows) / OpenGL (macOS、Linux)。</li><li><b>CPU エンジン:</b> NEON (Apple Silicon) / SSE （その他）</li></ul> |
| **Substance Player** | DesignerとSubstance Playerの連携を管理： <ul><li><b>プレーヤーの場所を特定：</b>プレーヤーがインストールされている場所をDesignerに知らせます。</li><li><b>Playerをダウンロード：</b> PlayerをダウンロードできるSubstance Playerドキュメントの<a href="https://helpx.adobe.com/substance-3d-player/home.html">ページ</a>を開きます。</li></ul> |
| **プラグインマネージャー** | [プラグインマネージャー](../../scripting/plugin-manager/plugin-manager.md)ウィンドウを開きます。このウィンドウでは、Substance 3D Designer用の[Pythonプラグインのインストール、読み込み、および読み込み解除を行うことができます。](../../scripting/scripting.md) |


## Windows

| アクション | 説明 |
|:--|:--|
| **新しいエクスプローラー** | 新しいエクスプローラードックを開きます。 複数のエクスプローラーのドックを開くことができます。 |
| **新しい3D ビュー** | 新しい3D ビュードックを開きます。 複数の3D ビュードックを開くことができます。 |
| **新しいライブラリビュー** | 新しいライブラリドックを開きます。 複数のライブラリドックを開くことができます。 |
| **Pythonエディター** | [スクリプトの評価と作成](../../scripting/scripting.md)に使用するPython Editorを開きます。 |
| **レイアウトのリセット** | ワークスペースを既定のレイアウトにリセットします。 すべてのウィンドウが再配置され、一部のウィンドウが再び非表示になる可能性があります。 プログラムレイアウトに問題がある場合に使用します。 |
| **ウィンドウの最大化を解除** | 任意のパネルが&#x200B;*最大化*&#x200B;されている場合、このオプションは最大化を解除し、ウィンドウが最大化される&#x200B;*前*&#x200B;と同じようにレイアウトを復元します |
| **エクスプローラー** | [エクスプローラー](../the-explorer-window/the-explorer-window.md)を表示/非表示にします。 |
| **グラフ** | [グラフウィンドウ](../../interface/the-graph-view/the-graph-view.md)の表示/非表示を切り替えます。 |
| **パラメーター** | [プロパティ](../properties/properties.md)を表示/非表示にします。 |
| **コンソール** | コンソールウィンドウの表示/非表示を切り替えます。 |
| **3D ビュー** | [3D ビュー](../../interface/3d-view/3d-view.md)の表示/非表示を切り替えます。 |
| **依存関係マネージャー** | [依存関係マネージャー](../../interface/dependency-manager/dependency-manager.md)の表示/非表示を切り替えます。 |
| **2Dビュー** | [2D ビュー](../2d-view/2d-view.md)の表示/非表示を切り替えます。 |
| **ライブラリ** | [ライブラリウィンドウの表示/非表示](../../interface/the-library/the-library.md) |
| **メインツールバー** | メインツールバーの表示/非表示を切り替えます（クイックアクセスボタンのみ）。 |

>[!NOTE]
>
> Designerのパネル管理、カスタマイズ、およびワークフロー拡張機能について詳しくは、このドキュメントの[ワークスペースのカスタマイズ](../../interface/customizing-your-wor/customizing-your-workspace.md)を参照してください。

## ヘルプ

| アクション | 説明 |
|:--|:--|
| **Tutorials** | [Substance 3Dチュートリアル](https://substance3d.adobe.com/tutorials/)のWebサイト（以前のSubstanceアカデミー）を開きます。 |
| **リリースノート** | 最新バージョンの変更ログを含むウィンドウが開きます。 |
| **技術要件** | アプリケーションを実行するための技術要件が表示されます。 |
| **ドキュメント** | [このドキュメント](https://www.adobe.com/go/Substance-3D-doc-Designer_jp)で既定のWebブラウザーを開きます。 |
| **スクリプトドキュメント** | ローカルのPython APIドキュメント上でWebブラウザを開きます。 |
| **フォーラム** | Webブラウザーを[サポートコミュニティ](https://forum.substance3d.com/)フォーラムで開き、コミュニティに連絡して質問します。 |
| **バグの報告** | バグ報告ウィンドウを開きます。 |
| **ログのエクスポート** | 現在のログファイルを圧縮(.zip)ファイルに書き出して、テクニカルサポートに提供します。 |
| **フィードバックを送信** | Adobeの[サポートコミュニティ](https://www.adobe.com/go/Substance-3D-feedback-Designer_jp)ホームページでWebブラウザーを開きます。 |
| **Substance 3Dアセット** | サブスクライバー（以前のSubstance Source）の[プレミアム3Dコンテンツ](https://substance3d.adobe.com/assets)を参照します。 |
| **Substance 3Dコミュニティアセット** | [無料のコミュニティアセット](https://substance3d.adobe.com/community-assets/) （以前のSubstance share）を参照できます。 |
| **アカウントの管理** \* | AdobeアカウントのWebページを開きます。 |
| **サインイン/サインアウト** \* | Adobeアカウントにログイン/ログアウトできます。 |
| **ホーム画面** | [ホーム画面](../../interface/home-screen/home-screen.md)ダイアログを表示します。 |
| **新機能** | Designerの最新リリースに追加された機能がハイライトされた画面が表示されます |
| **ようこそ画面** \* | Designerの目的と[Substance 3Dエコシステム](https://helpx.adobe.com/jp/substance-3d.html)での役割を案内する画面が表示されます |
| **パートナー** | Designerのアドビパートナーが提供するサードパーティ統合に関する免責事項および通知にアクセスできます。 |
| **Substance 3D Designerについて** | バージョン番号など、アプリケーションとそのコンポーネントに関する情報が表示されます。 |

\*：これらのオプションは、[Adobe Creative Cloudデスクトップ](https://creativecloud.adobe.com/en/apps/download/creative-cloud)からインストールされたバージョンのDesignerでのみ使用できます。この場合、[Substance 3Dサブスクリプション](https://www.adobe.com/jp/creativecloud/plans.html?amp%3Bplan=individual#filter=3dar)が必要です。
