## <u>個別での演習環境の準備については対応いたしかねます。あらかじめご了承ください。</u>
## このページでインストールするソフトウェアは主に以下の講義で使用する予定です。
* NGS基本データフォーマット
* クオリティコントロールとNGS基本ツール
* エディタとスクリプト

***

### Macに解析用ソフトウェアをインストール

1. [Mac UNIX環境構築ガイド](https://github.com/nibb-unix/gitc202402-unix/blob/main/documents/terminal.pdf) に従って、Command Line Tools と Homebrew をインストール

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
brew install fastqc
brew install seqkit
brew install cutadapt
brew install sratoolkit
brew install samtools
brew install emacs
```

5. python3 のバージョンを確認

```
python3 -V
```

**Python 3.9.6** か、それ以上（3.10, 3.11...等）と出ればOK。　「**8**」に進む<br><br>
もし、```python3 not found``` と出たり、低いバージョンが出た場合は「**6**」に進むこと。<br><br>

6. Homebrew を用いて python3系をインストール

```
brew install python3
```

7. python3 と pip3 がインストールされたか確認、Python 3.9.6、pip 21.2.4... 等と出ればOK

```
python3 -V
pip3 -V
```

8. pip3 で pythonの数値計算用ライブラリ numpy をインストール
```
pip3 install numpy
```

9. pip3 でHTSeqをインストール
```
pip3 install HTSeq
```

10. FastQC 用のJavaをインストール
  * お使いのMacのCPUによってどちらかを選択
    * [Intel Mac](https://www.java.com/ja/download/) の緑のボタン（Download Java for macOS Intel） からダウンロードしてインストール
    * [M1/M2 Mac](https://javadl.oracle.com/webapps/download/AutoDL?BundleId=249543_4d245f941845490c91360409ecffb3b4) からダウンロードしてインストール

Java をインストールし終わったら、ターミナルに戻って```fastqc```と実行してみてください、FastQCの画面が起動すればOKです。<br>
**講義内では、FastQCのアイコンをダブルクリックして起動していますが、聴講の皆様はターミナルからfastqcコマンドで起動してください。**


11. 最後に
比較的新しいOSではインストールしたソフトがそのまま実行できず、システム設定の変更が必要です。

***

システム環境設定 - プライバシーとセキュリティ - プライバシー - デベロッパツール

ターミナル.app にチェック → Macのパスワード入力が促され、ターミナルが再起動されます

***


#### 参考：
* [Homebrew(パッケージ管理システム）(wikipedia)](https://ja.wikipedia.org/wiki/Homebrew_(%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E7%AE%A1%E7%90%86%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0))
* [Homebrewの使い方と用語集](https://github.com/nibb-unix/gitc202309-unix/blob/main/documents/brew.pdf)
* [python (wikipedia)](https://ja.wikipedia.org/wiki/Python)
* [pip (wikipedia)](https://ja.wikipedia.org/wiki/Pip)