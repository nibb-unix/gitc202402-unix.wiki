## <u>個別での演習環境の準備については対応いたしかねます。あらかじめご了承ください。</u>
## このページでインストールするソフトウェアは主に以下の講義で使用する予定です。
* NGS基本データフォーマット
* クオリティコントロールとNGS基本ツール
* エディタとスクリプト

***

### Macに解析用ソフトウェアをインストール

1. [Mac UNIX環境構築ガイド]([terminal.pdf](https://github.com/nibb-unix/gitc202402-unix/blob/main/documents/terminal.pdf)) に従って、Command Line Tools と Homebrew をインストール

2. Homebrew の formula を最新のものに更新
```
brew update
```

3. Homebrew に生物学用のformulaが収録されている brewsci/bio を tap で追加する
```
brew tap brewsci/bio
```

4. Homebrew を用いて各種ソフトウェアをインストール

```
brew install bowtie2
brew install fastqc (未インストールの場合）
brew install seqkit
brew install cutadapt
brew install sratoolkit
brew install samtools
brew install emacs
```

5. Homebrew を用いて python3系をインストール

```
brew install python3
```

6. python3 と pip3 がインストールされたか確認、Python 3.9.6、pip 21.2.4... 等と出ればOK

```
python3 -V
pip3 -V
```

7. pip3 で pythonの数値計算用ライブラリ numpy をインストール
```
pip3 install numpy
```

8. pip3 でHTSeqをインストール
```
pip3 install HTSeq
```

9. SRAtoolkitをインストール
以下のソフトウェアをダウンロードします。<br>
https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software<br>
* Intel Mac -> [MacOS x86-64 bit architecture](https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/3.0.10/sratoolkit.3.0.10-mac-x86_64.tar.gz)
* M1/2 Mac -> [MacOS Arm64 bit architecture](https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/3.0.10/sratoolkit.3.0.10-mac-arm64.tar.gz)

ダウンロードしたファイルを解凍すると、sratoolkit.3.0.10-mac-(x86_64 または arm64) というディレクトリができます。<br>
その中の「bin」ディレクトリの中に、アプリケーションが入っています。<br>
これらを全てホームディレクトリの下の「bin」ディレクトリにコピーします。

「ダウンロード」フォルダにダウンロードして解凍した場合
```
cd ~/Downloads
```

続き：
```
mkdir ~/bin
cp sratoolkit.3.0.10-mac-x86_64/bin/* ~/bin/
```

新しいOSではこのままでは実行できません。システム設定の変更が必要です。

***

システム環境設定 - セキュリティとプライバシー - プライバシー - デベロッパツール

ターミナル.app にチェック → Macのパスワード入力が促され、ターミナルが再起動されます

***


 
SRAtoolkit の実行には、１回だけ　vdb-config の実行が必要です。
```
~/bin/vdb-config --interactive
```
画面が変わりGUIになります。各タブは単語の頭文字のキーを押すことによって切り替えることができます。
cキーを押して、CACHEのみこのように設定します。

CACHE : uを押して使用するメモリを+で足します。1Mくらいで良いです。

それ以外はデフォルトのままにします。 sキーを押して設定を保存した後、xキーを押してこのモードを抜けてください。

その後、 sratoolkitのソフト（例えば fastq-dump）をフルパスで実行してみてください。

```
~/bin/fastq-dump
```
usageが表示されればOKです。
必要なら、 置いた場所（この例では ~/bin/） にコマンドサーチパスを通しておいてください。

#### 参考：
* [Homebrew(パッケージ管理システム）(wikipedia)](https://ja.wikipedia.org/wiki/Homebrew_(%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E7%AE%A1%E7%90%86%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0))
* [Homebrewの使い方と用語集](https://github.com/nibb-unix/gitc202309-unix/blob/main/documents/brew.pdf)
* [python (wikipedia)](https://ja.wikipedia.org/wiki/Python)
* [pip (wikipedia)](https://ja.wikipedia.org/wiki/Pip)