---
title: バージョン16.1
description: 新機能、改善点、バグの修正について詳しくは、 Substance 3D Designerバージョン16.1のリリースノートを確認してください。
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '1737'
ht-degree: 0%
---

# バージョン16.1

この16.1バージョンでは、読みやすさを向上させるための新しいグラフデザイン、互換性のあるパイプラインでマテリアルを使用するためのネイティブのMaterialX書き出し、Illustratorファイルの読み込みによってベクターアートワークをグラフで直接再利用することができます。 また、ビットマップの新しいサイズ変更オプションも導入されています。

*リリース日： 2026年12月8日*

<img src="./version-16-1.resources/version-16-1-banner.png" alt="Substance 3D Designerバージョン16.1バナー" style="margin-top: 32px; margin-bottom: 32px">


## 新しいグラフのデザイン

このグラフは、すべてのDesignerワークフローの中心であり、新しい外観に仕上がっています。

ノード、コネクター、カラーが再設計され、大規模なグラフを操作するベテランのユーザーでもDesignerを使い始めたばかりのユーザーでも、グラフを&#x200B;**読みやすくなりました**。 マテリアルを構築することは、この良い感じたことはありません。

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-graph-before-after.png" alt="Designer 16.0および16.1のグラフデザイン" />

### 現代的な外観

* **ノード**&#x200B;の角が丸くなり、境界線が細くなり、タイトルが鮮明になりました。
* **コネクター**&#x200B;が再設計され、折りたたみ、グループ化、&#39;入力を追加&#39;コネクターが追加されました。
* **選択とホバーの状態**&#x200B;が修正され、何を操作しているかをいつでも把握できます。
* **無効、ドッキングされ、空のノード**&#x200B;は、一目で識別できる専用の外観を備えています。
* **更新されたカラーパレット**&#x200B;を使用すると、ノードの種類をすばやく区別できます。また、項目の状態の色は、ズームアウトしても完全に表示されたままになります。

この新しいデザインは、グラフ、関数グラフ、FX-Mapグラフなど、すべてのグラフの種類に適用されます。

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-substance.png" alt="グラフの新しいデザイン" /><br><i>グラフ</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-function.png" alt="関数グラフの新しいデザイン" /><br><i>関数のグラフ</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-fxmap.png" alt="FX-Map グラフの新しいデザイン" /><br><i>FX-Map グラフ</i>
        </td>
    </tr>
</table>

### よりスムーズな操作

検索も修正されました。[検索バー](../../interface/the-graph-view/node-finder/node-finder.md)は、グラフの右上隅の&#x200B;**常に手の届く**&#x200B;位置にあります。ファジー検索ではより関連性の高い結果が返されます。
QOLを改善して、日々のグラフ編集を高速化することもできます。

* ショートカットを使用して追加されたノードは、現在、カーソル位置&#x200B;**に**&#x200B;作成されています。
* ポイントすると項目がハイライト表示され、重なっているノードの上に重なったノードが表示されます。
* `F`キーでフレーム化すると、選択した接続が無視され、選択したノードにフォーカスします。
* 新しいフレームは、**ランダムな色**&#x200B;で作成できます。
* フレームボックスを描画するときに`Alt`を押したままにすると、選択範囲の外に選択範囲が残ります。
* **[コネクター名の表示]**&#x200B;オプションがFX-Mapのグラフで使用できるようになりました。


## マテリアルXの書き出し

[MaterialX](https://materialx.org/)は、豊富なマテリアルや見栄えの開発コンテンツを表現するためのオープンスタンダードです。DCC、ゲームエンジン、レンダラーを通じて広くサポートされ、USDを通じて移植可能です。

Designer 16.0[&#128279;](../version-16-0/version-16-0.md#openpbr-support)で導入されたOpenPBRのサポートに従って、**SubstanceグラフをMaterialXマテリアルとして書き出し**&#x200B;できます。 Designerでマテリアルを1回作成し、数回クリックするだけで任意のMaterialXパイプラインに取り込むことができます。

<img style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-materialx-render.png" alt="DesignerからMaterialXとして書き出され、他のアプリケーションでレンダリングされたマテリアル" />

### グラフをMaterialXとして書き出す

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="50%" style="border: 0">
            <p>エクスプローラーのSubstanceグラフを右クリックし、<b>MaterialXとして書き出し</b>を選択するか、[出力の書き出し]ウィンドウで新しい<a href="../../compositing-graphs/export-materialx/export-materialx.md">MaterialXタブ</a>を開きます。</p>
            <p>Designerは、グラフのすべてのテクスチャと共に<code>.mtlx</code>ファイルを生成します。</p>
            <ul>
                <li>テクスチャマップ用の<b>専用フォルダー</b>を選択してください。</li>
                <li>出力は<b>グラフのマテリアルモデル</b>に対してチェックされるので、書き出されたマテリアルは有効です。</li>
                <li><b>ディスプレイスメント</b>はサポートされています。</li>
            </ul>
        </td>
        <td width="50%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-export-tab.png" alt="エクスプローラーコンテキストメニューのMaterialXとしてエクスポート" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>新しいタブを表示するスペースを確保するために、書き出し出力ウィンドウの既存のタブの名前が変更されました： **グラフから**&#x200B;は&#x200B;**テクスチャ**&#x200B;になり、**バッチ**&#x200B;は&#x200B;**バッチテクスチャ**&#x200B;になりました。

<img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-comp.png" alt="DesignerからMaterialXとして書き出され、他のアプリケーションでレンダリングされたマテリアル" />
<i>DesignerでレンダリングされたOpenPBRマテリアルを.matxファイルとして書き出してから、Arnoldを使用してAutodesk Mayaでレンダリングしました。</i>


## Illustratorファイルの読み込み

ベクターアートワークをまっすぐDesignerに取り込みましょう。 Adobe Illustratorファイル(`.ai`)は、[Photoshop文書](../../resources/psd-resource/psd-resource.md)と同様に、[ビットマップリソースとして使用](../../resources/ai-artboard-resource/ai-artboard-resource.md)できます。

ロゴ、デカール、ラベル、パターン…Illustratorでデザインを続け、アートワークを開始点として再利用することで、無限のマテリアルバリエーションを実現できます。

### Illustratorファイルのリンク

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>エクスプローラーの<b>リンク/Illustratorファイル</b>から<code>.ai</code>ファイルを<a href="../../resources/importing-linking-and-new/importing-linking-and-new-resources.md#linked-resources">リンク</a>するか、エクスプローラーーまたはグラフにドラッグ&amp;ドロップします。</p>
            <p>ファイルに複数のアートボードが含まれている場合、<b>画像を選択</b>ダイアログで必要なアートボードを選択できます。 各アートボードは独自のリソースになり、エクスプローラー内の<code>.ai</code>ファイルの下にネストされます。Photoshopドキュメントのレイヤーは現在と同じです。</p>
            <p><a href="../../interface/preferences-window/project-settings/project-settings.md">プロジェクト設定</a>の「ライブラリ」セクションにある<b>「Photoshopドキュメントのレイヤーを表示」</b>オプションも、Illustratorのアートボードに適用されるようになりました。</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-illustrator-explorer.png" alt="エクスプローラーでのアートボードのIllustrator" />
        </td>
    </tr>
</table>

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-illustrator-select-artboards.png" alt="Illustratorファイルのアートボードをリストした画像を選択ダイアログ" />

### グラフでのアートボードの使用

アートボードはビットマップノードでラスタライズされます。ビットマップノードはアートボードの&#x200B;**ネイティブ解像度**&#x200B;で作成され、ノードの&#x200B;**形式**&#x200B;を使用してレンダリングされます。 新しい[ビットマップのサイズ変更オプション](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md#parameters)と組み合わせると、アートワークを思いどおりに配置できます。

`.ai`ファイルがリンクされているため、Illustratorに保存された変更内容はDesignerに&#x200B;**自動的に再読み込み**&#x200B;されます。そのため、再読み込みすることなくアートワークの繰り返し処理を続行できます。 Photoshop文書のレイヤーについても同様です。

>[!NOTE]
>
>Illustratorファイルの読み込みは、WindowsおよびmacOSでのみ使用できます。


## ビットマップのサイズ変更オプション

ビットマップとグラフのサイズがほとんど一致しません。 [ビットマップ](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)ノードでは、ビットマップを出力する際の比率を完全に制御できるようになりました。これにより、ロゴ、デカール、その他の非正方形の画像の比率が維持されます。

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-stretch.png" alt="ビットマップノード：サイズ変更モードの伸縮" /><br><i>伸縮</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-keep-aspect-ratio.png" alt="ビットマップノード：縦横比を維持サイズ変更モード" /><br><i>縦横比を維持</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-no-resize.png" alt="ビットマップノード：サイズ変更モードなし" /><br><i>サイズ変更なし</i>
        </td>
    </tr>
</table>
<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>ビットマップノードで新しいパラメータを使用できます。</p>
            <ul>
                <li><b>サイズ変更モード</b>は、出力内のビットマップのサイズ変更を制御します。<i>伸縮</i>は出力全体（以前の動作および既定）に適用され、<i>縦横比を維持</i>はビットマップが収まるように拡大・縮小され、縦横比は維持されます。<i>サイズ変更なし</i>はビットマップが元のサイズに維持されます。</li>
                <li><b>アラインメント</b>では、ビットマップが出力に収まらない場合、ビットマップを<i>中央</i>または出力の<i>左上隅</i>に配置します。</li>
                <li><b>パディングの色</b>は、ビットマップの周囲の空きスペースを埋めます。</li>
            </ul>
            <p><b>Resize method</b>パラメーターでは、<i>滑らか</i>または<i>最も近い</i> フィルタリングを指定でき、サイズ変更が行われなければ無効になります。</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-fabric.png" alt="ファブリック" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>PhotoshopレイヤーおよびIllustratorアートボードから作成されたビットマップノードは、他のビットマップにもすでに採用されているため、レイヤーまたはアートボードのネイティブ解像度と一致する2つの解像度のパワーを使用するようになりました。


## その他の変更

### ベクターグラフィックの編集

SVGリソースの[ベクトル編集ツール](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)は、改良されたシェイプジェネレータとパスジェネレータ、新しいコンストラクションペンの動作、洗練されたシェイプモディファイヤとパスモディファイヤ、およびシェイプのアスペクト比をロックするための完全サポートによって強化されています。

### グラフアイコン

より正確なプレビューを行うための新しい社内レンダラー[3Dレンダラー](../../interface/3d-view/3d-renderers/3d-renderers.md)を使用して、グラフアイコンが生成されるようになりました。また、プロパティでアイコンにカーソルを合わせると、プレビューが大きく表示されます。


## リリースノート

### 16.1.0

*（2026年12月8日公開）*

### 追加日

* [3D ビュー] カメラをパンするときに、シーンをマウスカーソルの下に置いたままにする
* [3D ビュー] ASMではなくOpenPBRマテリアルを使用してシーンファイルをロードする
* [3D ビュー] 「GPU パストレーサー」を「GPUパストレーサー」に名前変更
* [ビットマップ]ビットマップノードにサイズ変更オプションを追加（サイズ変更モード、アラインメント、パディングカラー）
* [ビットマップ]ビットマップノードパラメータの説明を更新する
* [エンジン]バージョン9.7.0にアップデートする
* [書き出し] グラフをMaterialXとして書き出す
* [書き出し]カラースペースコンボボックスを非表示にします
* [書き出し] 「バッチ」タブの名前を「バッチテクスチャ」に変更
* [書き出し] 「グラフから」タブの名前を「テクスチャ」に変更
* [グラフ]グラフの外観とインタラクションを最新化する
* [グラフ] Substanceグラフの外観を更新する
* [グラフ]更新関数のグラフの外観
* [グラフ] FX-Map グラフのLookを更新する
* [グラフ]ショートカットを使用するときにカーソルの位置にノードを追加する
* [グラフ] フレームの作成時にランダムカラー（色相）を使用できるようにします
* [グラフ]ズームアウトしたときにアイテムのフルステートカラーを表示
* [グラフ]他のノードの上にホバーしたノードを表示
* [グラフ] Altキーを押しながらフレームを選択ボックスに入れない
* [グラフ]カーソルを合わせたときに項目を強調表示する
* [グラフ] 「F」キーを使用してオブジェクトをフレーム化する場合に、選択したコネクションを無視する
* [グラフ]検索バーは常に右上に表示されます。
* [グラフ] FX-Map グラフの「コネクター名の表示」グラフ情報オプションを有効にする
* [読み込み] iファイルを読み込み、ビットマップノードでアートボードをラスタライズする
* [読み込み] Illustratorアートボードをレンダリングするときにノードフォーマットを使用する
* [読み込み] UIでリンクしているビットマップリソースの一貫性を維持する
* [読み込み] 「Photoshopドキュメントのレイヤーを表示」設定をIllustratorアートボードに適用
* [読み込み]親子エクスプローラー（Photoshopレイヤー、Illustratorアートボード）のリソースレイアウトの改善
* [読み込み]ソースファイルが変更されたときに、IllustratorアートボードとPhotoshopレイヤーのリソースを自動再読み込みする
* [パラメータ]列挙パラメータに対して並べて表示ボタンを許可する
* [Player] Illustratorリソースをサポートする
* [プロパティ] グラフアイコンにツールチップを追加して大きなプレビューを表示
* [プロパティ]新しい3D ビューレンダラーでグラフアイコンを生成する
* [プロパティ] 「NormalXYZ」カラースペース属性の名前を「DirectX/OpenGL」に変更します
* [検索] グラフに検索ツールを常に表示します
* [SVG]変換ギズモのカーソルフィードバック
* [SVG]拡張パスジェネレータ
* [SVG]強化されたシェイプジェネレータ
* [SVG]シェイプの縦横比を固定する機能を完全にサポート
* [サードパーティ] Qt 6.8.9に対するアップデート
* [USDの書き出し]一般的な名前の代わりに、テクスチャの原点を使用して書き出されたテクスチャに名前を付ける

### 修正

* [2D ビュー] [ズームを保持]オプションが正しく復元されない
* 使用できないビットマップセットのUDIMを切り替えると、[2D ビュー]クラッシュが発生する
* [3D ビュー] 「レベルを調整」の値が0と1の場合は、同じ結果になります
* [3D ビュー] Designerを閉じる際のクラッシュ
* [3D ビュー]書き出したGLB/GLTF シーンが破損する
* [3D ビュー] 「現在のリソースから3Dリソースを作成」から作成されたシーンが&#39;&lt;pkg>/Resources&#39;に配置されていません
* [3D ビュー]特定のケースでは、初期化中にビューポートガベージでメモリが描画される
* [アクセシビリティ]出力の書き出しダイアログでステータスメッセージが自動的に通知されない（Windowsのみ）
* [アクセシビリティ] 「パターン」の横にあるメニューボタンに書き出し出力ダイアログのラベルが表示されない（Windowsのみ）
* [コンテンツ] 高さ押し出し: &#39;標準フォーマット&#39;パラメーターのエディターの種類が正しくありません
* [クラッシュ] Python組み込みモジュールを読み込むときにスタートアップクラッシュが発生する（Windowsのみ）
* [エンジン] ブレンドノード：編集されたクロップエリアでHDRマスクがGPU エンジンでクランプされる
* [エクスプローラー] &#39;New &lt;resource>&#39;は、クリックされたフォルダーに関係なく&#39;Resources&#39;にリソースを作成します
* [書き出し] 「出力を書き出し」ダイアログを開くと、「読み込み失敗」メッセージが表示される
* [グラフ]サイズ変更の方法が「最も近い」の場合、2の累乗を持つビットマップノードで結果が正しくない
* [グラフ]名前の変更を元に戻すと、ゴーストインスタンスでパスの更新ダイアログが表示されることがある
* [I/O] 「画像を選択」ダイアログに.webpおよび.surfaceファイルのサムネールが表示されない
* [読み込み]サムネールが「画像を選択」ダイアログの中央に表示されない（macOSのみ）
* [Library] グラフのサムネールを計算するとランダムにクラッシュする
* [PSD]拡張子が。PSD（大文字）のファイルが.psdとして読み込まれない
* [リソース]パッケージをリソースとしてリンクすると、そのコンテンツもリンクされます
* [検索]あいまい検索の問題を修正する
* [SVG]シェイプとパスの描画プレビューで、現在の塗りと線のカラーが無視される
* [UI]プラグインマネージャーダイアログにタイトルバーがないため、移動できない（macOSのみ）
* [UI]コンテキストで編集するときに曲線キーがスタックする
