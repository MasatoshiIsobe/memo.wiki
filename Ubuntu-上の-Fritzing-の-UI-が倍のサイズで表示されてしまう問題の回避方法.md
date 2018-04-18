# 原因は、QT

以下のサイトで、解決策が示されています。

https://github.com/fritzing/fritzing-app/issues/3259

    Here is a workaround that worked on Ubuntu:

    QT_AUTO_SCREEN_SCALE_FACTOR=0.75 ./Fritzing

QTの自動スクリーンスケール調整の不具合のようです。
と言っても、2016年から今(2018年４月)まで改善されていないので、不具合ではなく、仕様という認識なのでしょう。

上記参照サイトから、参照されている以下のサイトに詳しい解説があります。

https://wiki.archlinux.org/index.php/HiDPI#Qt_5

Ubuntuのランチャーに登録したFritzingのショートカットにこの環境変数を適用するには、以下のように「env QT_AUTO_SCREEN_SCALE_FACTOR=0.75」をExecに追加する必要があるようです。

~/.local/share/application/fritzing.desktop
```
[Desktop Entry]
Encoding=UTF-8
Version=1.0
Type=Application
Name=Fritzing
Icon=fritzing.png
Path=~/bin/fritzing-0.9.3b.linux.AMD64
Exec=env QT_AUTO_SCREEN_SCALE_FACTOR=0.75 ~/bin/fritzing-0.9.3b.linux.AMD64/lib/Fritzing
StartupNotify=false
StartupWMClass=Fritzing
OnlyShowIn=Unity;
X-UnityGenerated=true
```