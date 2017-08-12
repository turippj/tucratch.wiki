# How to use Tucratch
## Install
1. [releases](https://github.com/turippj/tucratch/releases)にアップロードされているアプリの中から`tucratch-0.2-win.zip`をダウンロードします
2. `tucratch-0.2-win.zip`を解凍するとインストーラが入っているのでインストールします
3. zipファイルの中にScratchに読み込ませるためのjsonファイルが入っているので、このファイルをインストール先に格納しておきます
3. ショートカットを作りたい時は`tucratch`アプリからショートカットを作成して下さい

## How to use
1. TURIPモジュールをPCに接続して、tucratchを起動して下さい
2. tucratchの初期画面に表示されるプルダウンメニューにTURIPモジュールがつながれているCOMポートが表示されるので、そのCOMポート名を選択して下さい(画像はMac版です. Win版ではCOMポートが表示されます)  

![初期画面](https://github.com/turippj/tucratch/blob/master/wiki/image/1.png)

3. ScratchOfflineEditorを起動して下さい
4. メニューバーの`File`をShiftキーを押しつつ選択すると、メニューの一番下に`Import experimental HTTP extension`が表示されるので、これを選択し、保存しておいた`tucratch.json`を読み込ませて下さい  

![メニュー画面](https://github.com/turippj/tucratch/blob/master/wiki/image/2.png)

5. `More Blocks`にブロック群が表示されますので、自由に組み合わせて試してみて下さい  

![Blocks](https://github.com/turippj/tucratch/blob/master/wiki/image/3.png)

6. ランプが緑色であれば正常ですが、赤色だった場合はHelperと正常に通信出来ていないので、Helperを再起動してみて下さい


