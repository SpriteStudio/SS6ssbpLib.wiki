========================================================

# SS6ssbpLib v1.0.0

  Copyright(C) Web Technology Corp. All rights reserved.

========================================================

## <a name="abut">概要
OPTPiX SpriteStudio 6 で制作したアニメーションデータを再生するための汎用C++ライブラリです。  
C++で作られたゲームやアプリに使用する事ができます。  
[更新内容はこちらのIssueを参照してください。](https://github.com/SpriteStudio/ssbpLib/issues)  

ssbpLib自体はファイルの読み込み、描画の機能を持っていません。  
ssbpのバイナリデータからアニメーション情報を解析しゲーム側の描画へリクエストを行う部分を担当します。  

ssbpファイルの読み込み部分、パーツステータスをもとに描画する部分を環境に合わせて作成していただくことで、プラットフォームに依存せずにOPTPiX SpriteStudio 6 で作成したアニメーションを表示させる事ができます。  

- 免責事項  
本ソフトウェアは**評価版**であり、動作検証、評価を目的として配布しているため、  
何らかの不具合が含まれている可能性があることをご了承いただいた上で、  
ご利用いただきますようお願い致します。  

## <a name="taiou">対応バージョン
過去バージョンについては[対応バージョン一覧](https://github.com/SpriteStudio/SS6ssbpLib/wiki/%E5%AF%BE%E5%BF%9C%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E4%B8%80%E8%A6%A7
)を参照してください。  
- 対応するSpriteStudio 6 SDKのバージョン  
対応するssbpファイルのフォーマットバージョンは5です。  
OPTPiX SpriteStudio 6 SDK v1.0.0に含まれるSs6Converterで動作確認をしています。  

- 対応するSpriteStudio 0 のバージョン  
対応するOPTPiX SpriteStudioのバージョンは6.0.0です。    

## （重要）SS5PlayerとSpriteStudioSDKの互換性について  
SpriteStudioSDKに付属されているSs5converterで出力するssbpファイルにはフォーマットバージョンが存在します。  
[フォーマットバージョンの一覧はこちら](https://github.com/SpriteStudio/SpriteStudio6-
SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)  
SS6Playerの対応しているフォーマットバージョンを確認し、対応したSs6converterを使用してください。  
フォーマットバージョンが異なる場合ssbpファイル読み込み時にエラーとなります。  
プロジェクトの都合などでssbpファイルのフォーマットを変更できない場合は動作している組み合わせを継続して使用する事を検討してください。  

## <a name="use">使用手順  
1. Ss6Converterを使ってアニメデータからssbpファイルを作製します。  
  Ss6ConverterはSpriteStudio6SDKに含まれています。  
 [こちらを参照してください](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)

2. プロジェクトへファイルを追加します。  
  本リポジトリに含まれるSSPlayerフォルダ以下のファイルをプロジェクトへ追加します。
  SSPlayerフォルダに含まれるフォルダ構成のまま追加してください。  
  ゲーム側で#include "SS5Player.h"を行うとプレイヤークラスを使用する事ができます。  


3. プログラム側へ組み込みます。  
  例として sample.sspj を変換して作られた sample.ssbp に含まれるアニメーションを再生する場合は以下の様になります。  
  ```
  #include "SS6Player.h"
  
  // SS6プレイヤーの宣言
  ss::Player *ssplayer;
  ss::ResourceManager *resman;


  //リソースマネージャの作成
  resman = ss::ResourceManager::getInstance();
  //プレイヤーの作成
  ssplayer = ss::Player::create();

  //アニメデータをリソースに追加
  //それぞれのプラットフォームに合わせたパスへ変更してください。
  resman->addData("character_template_comipo\\character_template1.ssbp");
  //プレイヤーにリソースを割り当て
  ssplayer->setData("character_template1");			// ssbpファイル名（拡張子不要）
  //再生するモーションを設定
  ssplayer->play("character_template_3head/stance");		// アニメーション名を指定(ssae名/アニメーション名)

  //表示位置を設定
  ssplayer->setPosition(1280/2, 720/2);
  //スケール設定
  ssplayer->setScale(0.5f, 0.5f);
  //回転を設定
  ssplayer->setRotation(0.0f, 0.0f, 0.0f);
  //透明度を設定
  ssplayer->setAlpha(255);
  //反転を設定
  ssplayer->setFlip(false, false);

  //---メインループで呼び出してください。---
  ssplayer->update(dt);					//プレイヤーの更新
  ssplayer->draw();					//プレイヤーの描画

  //---終了処理で呼び出してください。---
  終了処理で resman、player を delete してください。
  //SS5Playerの削除
  delete (ssplayer);
  delete (resman);
  ```

  その他の再生、制御方法についてはサンプルプログラムや SS5Player.hのPlayer クラスのコメントをご覧ください。  

## <a name="reference">リファレンス
  再生、制御方法については [SS5Player.h](https://github.com/SpriteStudio/ssbpLib/blob/master/Players/ssbpLib/SS5Player.h) のPlayer クラスのコメントをご覧ください。  

## <a name="sample">サンプルプログラム  
[DXライブラリ](http://homepage2.nifty.com/natupaji/DxLib/)でアニメーションを再生するサンプルプログラムを付属していますので移植する際の参考にしてください。  

VisualStadioでDXライブラリの設定を行い、sssample.cppファイルと、SSPlayerフォルダをプロジェクトに追加してください。  
Resourcesフォルダの中身を実行ファイルと同じ場所か、デバッグ＞作業ディレクトリに設定したフォルダにコピーしてください。  

Visual Studio Community 2015、DXライブラリ3.17aで動作を確認しています。  
ssbpとpngがあれば再生する事ができますが、Resourcesフォルダにsspjも含まれています。  

samples\DXLibrary\basic  
フォルダにサンプルプログラムが含まれています。  

## <a name="platform">プラットフォーム対応  
ssbpLibに含まれる、SS5PlayerPlatform.cpp　には環境に合わせて処理を作成する必要のある関数がまとめられています。  

- sspjファイルの読み込み 
- テクスチャの作成、解放 
- パーツの表示

を作成環境に合わせてカスタマイズしてください。

- Y座標の原点について  
  サンプルでは左下を原点（座標0,0）として上方向がプラスとなっています。  
  上方向をマイナスとして描画する場合、 
  void  Player::setPosition(float x, float y)内で、Yに画面の縦サイズから引いた値を設定する。  
  SS5Player.hに定義されている#define UP_MINUSを有効にしてください。（DXライブラリの2D機能で描画します）  

- 文字コードについて  
  ソースコードはUTF-8(CRLF)で記述されています。使用する環境に合わせて文字コードを保存しなおして使用してください。  
  Visual Studio Community 2015ではビルドできますがVisual Studio 2013以前では文字コードを変換する必要があるようです。  
  
## <a name="kanren">関連ライブラリ  
- ssbpLib For HSP  
  HSPでssbpを読み込みアニメーションを行うランタイムDLLです。  
  [こちらを参照してください。](https://github.com/SpriteStudio/ssbpLib/wiki/ssbpLibForHSP)  

## <a name="kanren">派生ツール  
- ssbpToXML  
  ssbpをXMLに変換するコンバータです。  
  [こちらを参照してください。](https://github.com/SpriteStudio/ssbpLib/wiki/ssbpToXML)  

## <a name="seigen">制限される機能
- カラーブレンドについて  
  サンプルではカラーブレンド乗算のみ対応しています。それ以外のカラーブレンド方法を利用する場合は独自のシェーダーを作成しないと実現できないと思います。  
  サンプルではシェーダーの部分はコメントになっているため、作成する場合はssShader_frag.h、CustomSpriteのコメントとなってるシェーダー処理を参考にしてください。  

- XY回転について
  内部的には座標の計算は行っていますが描画に反映させていません。

- モーションブレンドについて  
  モーションブレンド再生を行うためには遷移前、遷移先のアニメーションの条件を満たす必要があります。  
  必要な条件は[こちらを参照してください。](https://github.com/SpriteStudio/ssbpLib/issues/9)  

- 互換性設定について  
  アニメーションのプロジェクトの設定＞互換性の項目は次にチェックをつけて使用してください。
  - エフェクト機能を使用するをオン  
  - それ以外の互換性設定をオフにする  

- DXライブラリでの色合いについて  
  不透明度が設定されたパーツの色合いがSpeiteStudio上と異なります。  
  適用している不透明度の値は同じようなので、色合いの違いについてはDXライブラリ特有の仕様となります。  

## <a name="download">ダウンロード
Players フォルダの ssbpLib フォルダの中にソースファイルとヘッダファイルがあります。  
任意のプロジェクトに追加して使用してください。  
[各バージョンのダウンロードはこちら](https://github.com/SpriteStudio/ssbpLib/releases)  

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/ssbpLib/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/ssbpLib/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/ssbpLib/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/ssbpLib/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/ssbpLib/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[ssbpLib]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

### 旧バージョンのドキュメントについて
[SpriteStudioArchiveをご参照ください。](https://github.com/SpriteStudioArchive)  

========================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。