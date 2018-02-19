# Ubuntu MATE on Raspberry Pi でアップデートされたFirefox 55以降が動作しない件

Raspberry Pi に Ubuntu MATE をインストールして、sudo apt upgrade を行うと、Firefoxが最新版に更新されますが、Firefoxが起動できなくなります。現状では、以前のバージョン(52)に戻すしか方法がありません。とりあえずWebを見るために、Chromiumをインストールするという手もあります。($ sudo apt install chromium-browser) 

## 参考URL

https://www.raspberrypi.org/forums/viewtopic.php?t=190945

## 手順

1. 現在の動かないFirefoxをアンインストール
```
$ sudo apt-get purge firefox
```

2. Firefoxのdebパッケージをダウンロード  
何かしらの方法（FileZilla, Chromium, ftpコマンドなど）で、次のFTPサイトに接続します。  
ftp://ports.ubuntu.com/

3. 次のフォルダまでフォルダをたどります。  
ftp://ports.ubuntu.com/ubuntu-ports/pool/main/f/firefox/

4. 次のファイルをダウンロードします  
firefox_52.0.2+build1-0ubuntu0.12.04.1_armhf.deb  
firefox-locale-ja_52.0.2+build1-0ubuntu0.12.04.1_armhf.deb

5. インストールします。
```
$ sudo dpkg -i firefox_52.0.2+build1-0ubuntu0.12.04.1_armhf.deb
$ sudo dpkg -i firefox-locale-ja_52.0.2+build1-0ubuntu0.12.04.1_armhf.deb
```

6. 次のコマンドでFirefoxの更新をブロックします。
```
$ sudo apt-mark hold firefox
$ sudo apt-mark hold firefox-locale-ja
```

正常に起動できるFirefoxが利用できるようになった場合は、次のように更新のブロックを解除できます。
```
$ sudo apt-mark unhold firefox
```

これで以前と同じ旧バージョンのFirefox(日本語版)が起動するはずです。