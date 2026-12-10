---
source-git-commit: 47c41fe42fd87d402ccf62160887ac33a1d6395f
workflow-type: tm+mt
source-wordcount: '585'
ht-degree: 0%
---
# TODO


## 一般

### ツール

* [ ディレクトリページの]テンプレート+現在の階層に基づいてページを更新するスクリプト
* [ ]既存のノードページを指定されたテンプレートに更新します

### 追加

* [ ]グラフの凡例
* [ ]個のチュートリアルリンク（Whileループ、...）
* [ ]ショートカット： macOSのタッチパッドショートカットを追加します
* [ AdobeDocs上のPython APIドキュメントの]エントリポイント
* [ 「ドキュメント」ポップアップページの]例
* [ ]技術的な問題>アプリケーションが開始しない： WindowsでVC Redistを手動でインストールします
* [ ]用語集：
  * [ ] HDR
  * [ ]メタネス/メタリック
  * [ ] HDR
  * [ ] Specular
  * [ ] 高さマップ
  * [ ]の不透明度
  * [ ]フルスタム
  * [ ] 正接領域
  * [ ]シード/ランダムシード
  * [ ] FX-Map
  * [ ] ピクセルプロセッサー
  * [ ]プリセット
  * [ ]ラスタライズ
* [ ]管理するAGENTS.mdおよびスキルの更新：
  * [ ]枚の画像：中央揃え、ズーム
  * [ ]テーブル：自動/固定レイアウト、テキストアラインメント
* [ ] DESIGNER-12465: 高さマップが存在しないかフラットな場合、`Refine level`パラメーターは無効です
* [ ] DESIGNER-12652 : OpenGLレンダラーに関するパフォーマンストラブルシューティングガイドを紹介します
* [ ] DESIGNER-11866: Tonemapping関数
* [ ] DESIGNER-10655:ピクセルプロセッサーおよびFX-Mapsのサンプルプロジェクトに例とリファレンスを追加します

### 変更点

* [ ]スプラインの優先順位を付けるために、[スプラインの再構築](help/learning-tutorials/workflows/working-with-path-and-splines/working-with-path-and-spline-tools.md)を行います
* [ ]新しい定数値ノードを考慮して`values-in-compositing-graphs`ページを更新します（黄色のアウトラインの記載を削除します）
* [X] [substance-compositing-nodes.md](/help/compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)の継承 コネクタービジュアルを更新するグラフ
* [ ]ナビゲーションピンのgifを[navigation-navigation-view.md](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.md)ページと[the-navigation-view.md](help/interface/the-graph-view/the-graph-view.md)ページの両方で繰り返すか、一方のピンでのみグラフを表示するかを決めます。
  * [ ]これを完了したら、ピンページから[古いgif](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.resources/graph-pin_jumping.gif)を削除します。
* [ ] [3d-シーン-resource.md](help\resources\3d-scene-resource\3d-scene-resource.md)ページを更新します（古いGIF、メッシュと呼ばれるシーン、シーンのUDIM状況に関する古い情報）
* [ ] &#39;P&#39;入力&#39;セクションの[working-with-sdf-functions.md](help\learning-tutorials\workflows\working-with-sdf-functions.md)ページを更新してください。GIFが変更されました。それに応じて説明を更新する必要があります
* [ ]ノードリファレンスページの更新パネルのビジュアル（ノードではない）は、機械的には古いものではありませんが、非常に古いバージョンに見えます（特に、グラデーションやレベルなど）

### 修正

* [ ] [overview.md](help/getting-started/overview/overview.md)のアイコンサイズを修正
* [ ] `BnW spots 2`ページの壊れた画像を修正
* [ ]ノードページの最初のサンプルイメージのリンクを修正します(例： 新規ノイズ)
* [X] [manage-parameters.md](help/compositing-graphs/manage-parameters/manage-parameters.md)の最後に空の列があるかどうかの確認

### 調査する

* [ ]前後のコンポーネント


## バージョン16.1

### グラフ再設計

* [X]の合成グラフ
  * [X] アトミックノード
  * [ ]個の関連ページ
* [ ]関数グラフ:
  * [ ] アトミックノード
  * [ ]カテゴリの色
* [ ] FX-Maps
* [X]個のグラフビュービジュアル
* [X]個のグラフ項目
* [X]ノードファインダー

### 学習ハブ（`learning`分岐）

- [X] SBSファイルのダウンロードをブロックする方法を理解する（[こちら](https://adobe-3di.slack.com/archives/CMF1JGMLY/p1790005804708379)から回答）
- [X]公開したり、ToCに含めたりすることなく、ページをライブテストする方法を理解します。
  - ページ： `hold: true`を前付に追加
  - ToC: ToC項目に`{hide-from-toc}`タグを追加します
- [X]サンプルの一覧のフィルタリングオプションを表示：マイクロサイト？ （[例](https://experienceleague.adobe.com/ja/tools/campaign-error-codes)）
  - アプリ内ライブラリの有無を確認する
- [ ]サンプル項目の作成を自動化
  - [ ]ファイル(JSON、YAML、...)からのインジェストメタデータ —> SBS情報を使用（グラフ属性とメタデータが存在する場合はそれを使用）
  - [ ] SBSバージョンから最小バージョンを作成します
    - [ ] DesignerのバージョンごとにSBSのバージョンを設定し、参照を照会します
  - [X]インラインサムネイル（クリックすると拡大表示）
  - [X] `Beginner-friendly`マーカー
- [ ]サンプル作成者にSBS検証ツールを提供する
- [X]は、3Dアセットからダウンロード可能なSBSファイルについてメンションします（アクティブなサブスクリプションを使用）

#### 追加

* [X]のランディングページ

用語集のマイクロサイト

### `.ai`ファイルのインポート

* [X] `.ai`リソースページの追加
* [X] `.psd`リソースページの追加
* [X]更新`bitmap-resource`ページ
* [X]更新`vector-graphics`ページ
* [X]更新`resources`ページ

### マテリアルXの書き出し

* [X] `export-materialx`ページを追加
* [X]更新`exporting-bitmaps`ページ
* [X]更新`glossary`ページ
* [X]カラースペースの処理の詳細

### その他

* [X]新しいパラメーターを含めるように`bitmap` アトミックノードページを更新します
* [X]選択範囲のフレームを無視する新しい修飾子を使用して`frame`ページを更新します
* [X] `version-16-1`ページの新しいコンテンツにリンクを追加します
* [X]環境設定のランダムフレームカラーの新しいオプション
* [ ]新しいインタラクションのビジュアル表示で`vector-editing-tools`ページのビジュアルを更新します
* [X] &#39;GPU パストレーサー&#39;の名前を&#39;GPUパストレーサ&#39;に変更します
