## <u>個別での演習環境の準備については対応いたしかねます。あらかじめご了承ください。</u>
## このページでインストールするソフトウェアは主に以下の講義で使用する予定です。
* NGS基本データフォーマット
* クオリティコントロールとNGS基本ツール
* エディタとスクリプト

***

### windows WSLでの環境構築

NGS解析入門で使用する各ソフトウェアを、Windows10,11 で使用するための設定方法です。<br>
なお、事前に Windows Subsystem for Linux （WSL）がインストールされていることが前提です。

参考） https://learn.microsoft.com/ja-jp/windows/wsl/install

以下、使用したディストリビューションは Ubuntu 20.04.2 LTS です。

0. WSLとWindowsのディレクトリ位置

WSLを起動するとカレントディレクトリが /mnt/c/Users/(Windowsのユーザー名） になります。<br>
これはWindowsでいうところの 「C:\ユーザー\ユーザー名」 にあたります。<br>
WSLでのホームフォルダは /home/ユーザー名 であり、起動時のカレントディレクトリとは異なります。

lsコマンドで確認すると、デスクトップやダウンロードが見えます。<br>
Windowsのデスクトップに置いたファイルをWSLで扱いたい場合、以下のディレクトリを参照します。<br>
```
/mnt/c/Users/ユーザー名/Desktop/
```

***

1. Ubuntuの更新

WSL上で以下のコマンドを実行します。
```
cd
sudo apt update
sudo apt dist-upgrade
```

err
https://qiita.com/ryosukeYamazaki/items/c04ec3ff78aac6eb8d26


sudo apt dist-upgrade は更新されたファイルをDLしてアップデートします。時間がかかる場合があります

2. 続けて各種ソフトウェアのインストール<br>
　```Do you want to continue? [Y/n]``` の質問が出たら「**Y**」(Yes) を入力してリターン
```
sudo apt install emacs
sudo apt install bowtie2
sudo apt install samtools
sudo apt install cutadapt
sudo apt install fastqc
sudo apt install wget
```

3. sratoolkit のダウンロード
```
wget https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-ubuntu64.tar.gz
tar zxvf sratoolkit.current-ubuntu64.tar.gz
```

4. seqkit のダウンロード
```
wget https://github.com/shenwei356/seqkit/releases/download/v2.6.1/seqkit_linux_386.tar.gz
tar zxvf seqkit_linux_386.tar.gz
```


5. sratoolkit と seqkit をインストールする （≒パスを通す）

* ダウンロードしたソフトウェアを使うために、ホームディレクトリの下に「bin」というディレクトリを作成し、そのディレクトリにパスを通す （パスの詳細についてはUNIX基本コマンドで履修予定）<br>
* WSL2から抜けて、「メモ帳」を起動する
* ファイル名は、bash_profile.txt　　とし、中に以下の内容を書いてデスクトップに保存する
```
PATH=$PATH:~/bin
PATH=$PATH:~/.local/bin
export PATH
```
* WSL2を再起動し、以下のコマンドを実行する。これは、先のファイルを".bash_profile" と改名して「WSL2の」ホームディレクトリに保存している
* WSL2を起動してすぐの状態では、「Windowsの」ホームディレクトリにいることに注意

```
cd Desktop
cp bash_profile.txt ~/
cd
mv bash_profile.txt .bash_profile
source ~/.bash_profile
```
* ソフトウェアを、パスを通したディレクトリ（~/bin）に置く

```
mkdir ~/bin
mv seqkit ~/bin/
cp sratoolkit.3.0.10-ubuntu64/bin/* ~/bin/
```
```seqkit``` コマンドを実行し、使い方がずらずら出れば成功<br>

6. 最後に
* **講義内では、FastQCのアイコンをダブルクリックして起動していますが、聴講の皆様はターミナルから```fastqc```コマンドで起動してください。**


GoodLuck