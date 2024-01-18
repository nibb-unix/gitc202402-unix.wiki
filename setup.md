# 聴講参加のための環境構築
今回のトレーニングコースはオンサイトとオンラインのハイブリッド開催となります。聴講生の皆さんは、以下ガイドにしたがって、事前にお手持ちのコンピュータで環境を構築しておいてください。

## 聴講時に主に使う配信ツール
* オンラインレクチャーのためのソフトウェアをお手持ちの端末にインストールしてください。
  * Zoom　
    * https://zoom.us/
    * 講義はZoomで配信されます。
    * クライアント版を推奨いたします。
    * インストール・利用方法は[こちら](https://github.com/nibb-unix/gitc202402-unix/blob/main/documents/Zoom_setup.pdf)
    * **可能な限りアップデートを行っていただき、バージョン5.17以上での利用をお願いします。**

## 講義内で使用する解析用ソフトウェア
* コースで使う解析ソフトウェアをお手持ちの端末にインストールしてください。
  * R
    * https://www.r-project.org/
  * FastQC
    * Java が必要です。
      * [Intel Mac](https://www.java.com/ja/download/) の緑のボタン（Download Java for macOS Intel） からダウンロードしてインストール
      * [M1/M2 Mac](https://javadl.oracle.com/webapps/download/AutoDL?BundleId=249543_4d245f941845490c91360409ecffb3b4) からダウンロードしてインストール
    * FastQCのダウンロード
https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
    * M1/M2チップのMacをお使いの場合は以下の手順に従って動かしてください。
      1. FASTQCをダウンロード後、Control+ダブルクリックで開く。場合によっては[Rosetta](https://support.apple.com/ja-jp/HT211861)を導入する。
      2. [oracle.com/java/technologies/downloads/#java17](http://oracle.com/java/technologies/downloads/#java17) から、macOS　ARM64 DMG Installer をダウンロードしてインストール
  * 表計算ソフトウェア（必須ではありません）
    * データの閲覧にのみ使用します。
    * Excel, Numbers, LibreOffice, OpenOffice Calc など何を使用しても構いません。

  * 残りのソフトウェアを下記の記事に従ってインストールしてください
    * [Mac](https://github.com/nibb-unix/gitc202402-unix/wiki/Mac_app)
    * [Windows](https://github.com/nibb-unix/gitc202402-unix/wiki/Win_app)

## デュアルディスプレイの推奨
* 本講習は一般的なノートPCでも受講いただけますが、下記の環境であるとより一層受講しやすくなります。
  * デュアルディスプレイ(講義画面(Zoom)と演習画面(ターミナルやRなどのアプリケーション)を分離するため)
  * 安定したネット通信ができる環境