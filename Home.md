<img width="630" alt="ics_no_vortex" src="https://user-images.githubusercontent.com/5088152/135590511-6e6afff4-8a73-4dea-a288-851934f7868c.png">

## サポート終了のお知らせ 

本アセットは2023/12/01をもちまして株式会社ＣＲＩ・ミドルウェアによるアップデート、およびサポートを終了いたします。  
これまでご意見をくださった皆様、実際にご利用いただいた皆様には心から御礼申し上げます。  

サポートは終了しますが、当GitHubリポジトリの公開は当面継続していく予定です。  
新たにクローン、フォーク等してご利用いただくことに制限はございません。  
またプルリクエストを頂いた場合、内容を検証しマージを検討いたします。

以上、ご理解、ご了承のほどよろしくお願い致します。  

2023/11/16 更新

## <a name="about">概要

OPTPiX IndexColorShader for Unity (以下ICS) は Unity でインデックスカラーのテクスチャーを利用可能にするアセットです。  
インポーターで生成されたマテリアルを指定することで任意の描画オブジェクトでインデックスカラーを使用することができます。

### 特徴

1. パレットチェンジ（動的に任意のパレットデータに変更）できます。
1. テクスチャースケール時のBilinearフィルターに対応しています。
1. Unityの標準インポーターを経由しないため、パレット内の色の並び順が維持されインポート時間も短縮されています。

### インデックスカラーの優位点

平均的な圧縮テクスチャーとデータサイズは同等(8bpp)になりますが、以下のような様々なメリットがあります。

1. ぼやけ、滲みといった劣化が無く、ブロックノイズも出ない。
1. ダイレクトカラーからの変換処理が圧倒的に高速。(Unityへのインポート時間も圧縮処理が無いため非常に高速です)
1. 変換された画像はPCの標準的なビューアーアプリで開いてプレビューできる。
1. ビルドするプラットフォーム別に画像ファイル(ETC2/PVRTC/ASTCなど)を用意しなくてよい。
1. パレットチェンジによる色変えができる。(後述の[デモ](Home#demo)を参照)
1. OpenGL ES2までしかサポートしない旧いハードウェアでも描画が可能。

#### [製品ページはこちらです。](https://www.webtech.co.jp/indexcolorshader/)

### ダイレクトカラーからインデックスカラーに変換するツール

インデックスカラーの画質は減色エンジンの性能に大きく左右されます。  
[OPTPiX ImageStudio](https://www.webtech.co.jp/imagestudio/) では高品質な減色はもちろん、重要領域の指定といったアドバンスドな機能もサポートします。  
インデックスカラーの品質、有用性を確かめるために是非一度お試しください。
[詳しくはこちら](https://www.webtech.co.jp/imagestudio/evaluate.html)

## <a name="demo">デモ

#### カラーバリエーション

複数のパレットを用意し、キャラクタ毎に色を替える例です。  
<img src="https://user-images.githubusercontent.com/5088135/127124059-4d54cee2-d21d-43b8-8da4-617904664665.png" width="40%" height="40%">

- パレットの内容
  - ![2021-08-02_12h52_32](https://user-images.githubusercontent.com/5117608/127802423-058a12fe-51d0-4a7e-a774-cf28edc4953c.png)
  - ![2021-08-02_12h51_37](https://user-images.githubusercontent.com/5117608/127802440-6bdcb85f-e17d-4c75-8b48-0aee2a50b5b4.png)
  - ![2021-08-02_12h58_10](https://user-images.githubusercontent.com/5117608/127802559-40c69aab-2c5d-4a1f-9d45-84653d4127a8.png)

#### パレット間のトランジション

パレットのカラー値を線形補間で滑らかに変化させています。  
一部のカラーのみフェイドアウトさせるような事もできます。  
<img src="https://user-images.githubusercontent.com/5088135/127124181-ca61b5e0-2e13-4ca1-b704-07ad1b8afe63.png" width="40%" height="40%">

#### 入れ替えによるアニメーション

応用例としてロボットに光が反射する様子をパレットの変更のみで行っています。  
<img src="https://user-images.githubusercontent.com/5088135/127124082-037a39b2-3af1-41fe-a33d-52bd4e4d48cf.png" width="20%" height="20%">

#### バイリニアフィルター

テクスチャーの拡大縮小時にバイリニアフィルターリングを指定できます。  
<sub>
補足：インデックスカラーテクスチャーの場合、サンプリングされるデータはRGBAのカラー値ではなくパレットのインデックス値になっているため、パレットデータを参照しカラー値を取得してからブレンドする必要があります。この処理をICSのピクセルシェーダで行っています。
</sub>

|無し|有り|
|--|--|
|<img src="https://user-images.githubusercontent.com/5088135/127129445-8dac466a-1fab-44dd-8c11-bb3ff0bb49e2.png" width="275" height="317"> | <img src="https://user-images.githubusercontent.com/5088135/127129448-f65d9958-9599-4324-998e-fb064031f0c7.png" width="275" height="317"> |

#### デモデータとサンプルプログラムは[こちら](Home#sample)からダウンロードできます。

## <a name="license">ライセンス

本プログラムのライセンスは**修正BSDライセンス**です。  
条文は[LICENSEファイル](https://github.com/OPTPiX/IndexColorShaderForUnity/blob/master/LICENSE)をご覧ください。  

**OPTPiX IndexColorShader for Unity を組み込んたUnityプロジェクトをリリースする場合は、ご連絡をお願いいたします。**  
[ご連絡はこちらから](https://ssl.webtech.co.jp/form/inquiry_parse.php?ics)  

## <a name="environment">Unity Editor の動作環境

- バージョン：2021 LTS, 2020 LTS, 2019 LTS (2021.3.4f1, 2020.3.35f1, 2019.4.39f1で動作確認済み)。v1.1.0 で Apple Silicon 版に対応。
- OS: Windows/Mac

### <a name="platform">対象プラットフォーム

OpenGL ES 2.0 以上、及びプログラマブルシェーダーに対応したハードウェア。※Unityでビルドできるプラットフォームに限ります。

## <a name="download">ダウンロード

#### 最新のソースファイル

- Clone (Macではこちらを推奨)
   - https `git clone https://github.com/OPTPiX/IndexColorShaderForUnity.git`
   - ssh `git clone git@github.com:OPTPiX/IndexColorShaderForUnity.git`
- [UnityPackage形式](https://github.com/OPTPiX/IndexColorShaderForUnity/blob/main/ICS_for_Unity.unitypackage?raw=true)
- [zip形式](https://github.com/OPTPiX/IndexColorShaderForUnity/releases/latest) `Assets → Source code(zip)` をダウンロードしてください。
- [リリース一覧](https://github.com/OPTPiX/IndexColorShaderForUnity/releases)

#### <a name="forMacUsers">macOS Catalina 以降で利用する場合はCloneで取得してください。

macOS Catalina 以降で .unitypackage または zip形式でダウンロードした場合、セキュリティ警告が表示されるため導入手順が複雑化します。  
このため、Cloneによる取得を強く推奨しております。  
ダウンロードによる取得の手順については[こちら](HowToInstallArchiveOnMac)を参照ください。

#### <a name="sample">サンプル

- [UnityPackage形式](https://github.com/OPTPiX/IndexColorShaderForUnity/blob/main/ICS_for_Unity_Sample.unitypackage?raw=true) ※先にICSのソースファイルをインポートしておく必要があります。
- [サンプルを含むブランチ](https://github.com/OPTPiX/IndexColorShaderForUnity/tree/sampledevelop)

## <a name="usage">使用手順

- [ICSの導入からインデックスカラーテクスチャーの表示まで](Usage)
- [ICSスクリプトリファレンス](Script_Top)

## <a name="support">サポート

### 重要

**2023/12/01をもちまして株式会社ＣＲＩ・ミドルウェアによるサポートは終了します。**

ご質問・ご要望・不具合報告については[Issue](https://github.com/OPTPiX/IndexColorShaderForUnity/issues/)で受け付けております。  
Issue の投稿内容は即時**一般公開**されますので、個人情報や機密情報を記載しないようご注意ください。    

非公開のお問い合わせを希望される方は[こちら](https://ssl.webtech.co.jp/form/inquiry_parse.php?ics)からお寄せ下さい。

## <a name="inquiry">お問い合わせ

[お問い合わせ](https://ssl.webtech.co.jp/form/inquiry_parse.php?ics)

========================================================

株式会社ＣＲＩ・ミドルウェア    
https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

========================================================
