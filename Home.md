# Amazon Echoで動作するリモコンをつくってみる
Linuxのオープンソース赤外線リモコンスイートを使用して、Amazon Echoから操作できる学習リモコンを作ります。

## リモコンハードウェア
Raspberry Pi Zero W の GPIOに、赤外線LEDと赤外線リモコン受信モジュールを接続します。

赤外線リモコンモジュール：　[OSRB38C9AA](http://akizukidenshi.com/catalog/g/gI-04659/)

赤外線LED：[OSI5LA5113A](http://akizukidenshi.com/catalog/g/gI-12612/)

GPIOでLEDをドライブします。LEDの標準順方向電流IF=50mAに対して、Raspberry Pi Zero W の GPIOの最大出力電流は16mAで、LEDに十分な電流を供給できません。そこで、GPIOでトランジスタを駆動してLEDには+5V電源から電流を供給します。

NPNトランジスタ：[2SC1815GR 60V 150mA](http://akizukidenshi.com/catalog/g/gI-00881/)

## Raspbian Stretchのインストール

## 赤外線学習リモコン LIRCをインストール
    pi@raspberrypi:~ $ sudo apt-get update
    pi@raspberrypi:~ $ sudo apt-get install lirc

## コンフィグ設定
    /boot/config.txt
    
    # Uncomment this to enable the lirc-rpi module
    dtoverlay=lirc-rpi:gpio_out_pin=17,gpio_in_pin=18,gpio_in_pull=up