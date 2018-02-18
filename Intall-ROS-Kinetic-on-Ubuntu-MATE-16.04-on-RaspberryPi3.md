# Intall ROS Kinetic on Ubuntu MATE 16.04 on RaspberryPi3

RapsberryPi3にUbuntu MATE 16.04をインストールし、ROS Kineticをインストールします。
以下のリファレンスサイトの情報を参考にしました。

## RaspberryPiを入手

どこかで RaspberryPi を入手してください。

[Raspberry Pi 3 コンプリートスターターキット (Standard 32G)](http://amzn.to/2ECQG2n)
* Raspberry Pi 3 本体（海外製）
* ケース
* ヒートシンク
* ケーブル（HDMI, USB, Ethernet)
* 電源 (5V3A)
* microSD 32GB

個別に購入
* [Raspberry Pi 3 本体(日本製) + ケース](http://amzn.to/2BBWciX)
* [電源セット(5V 3.0A)－Pi3フル負荷検証済](http://amzn.to/2Hsn45B)
* [Samsung microSDカード 32GB EVO Plus](http://amzn.to/2EAZi9v)

## リファレンスサイト:
* https://www.intorobotics.com/how-to-install-ros-kinetic-on-raspberry-pi-3-ubuntu-mate/
* https://ubuntu-mate.org/raspberry-pi/
* http://wiki.ros.org/kinetic/Installation/Ubuntu

## Ubuntu MATE 16.04 のインストールと設定

以下の手順で、Ubuntu MATE 16.04 を microSD(32GB) にインストールして、起動し、環境を整えます。

1. Ubuntu MATE のイメージをダウンロード  
https://ubuntu-mate.org/raspberry-pi/  
[Download Ubuntu MATE] ボタンをクリック。  
[RaspberryPi] をクリック。  
[16.04.2 (Xenial)] をクリック。   
[ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img.xz] をクリックでダウンロード開始。  

2. 必要なツールをインストール  
インストールに必要となる解凍ツールとｇddrescueをインストール。  
```
$ sudo apt-get install gddrescue xz-utils
```

3. イメージを解凍して microSD へ書き込む  
書き込み先の /dev/sdx は、自分のmicroSDのデバイスファイルに合わせて変更すること。  
lsblk コマンドで確認できる。  
```
$ unxz ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img.xz
$ sudo ddrescue -D --force ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img /dev/sdx
```

4. 作成した microUSB から RaspberryPi 上で Ubuntu MATE を起動

5. Ubuntu MATE を設定
```
$ sudo apt update
$ sudo apt upgrade
$ dpkg-reconfigure keyboard-configuration
  "Sun Type 7 USB (日本語レイアウト) / 日本語 106 キー"
  日本語
  日本語 - 日本語（かな 86）
  切り替えなし
  一時切り替えなし
  キーボード配置のデフォルト
  コンポーズキーなし
  No
$ sudo apt-get install ibus-mozc
$ sudo apt-get install chromium-browser
  upgrade により firefox が起動しなくなってしまったため
```

## ROS Kinetic (armhf) のインストール

```
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
$ sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
$ sudo apt-get update
$ sudo apt-get install ros-kinetic-desktop-full
$ sudo rosdep init
$ rosdep update
$ echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
$ source ~/.bashrc
$ sudo apt-get install python-rosinstall python-rosinstall-generator python-wstool build-essential
$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws/
$ catkin_make
$ echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
$ source ~/.bashrc
```
