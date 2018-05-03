# Amazon Echoで動作するリモコンをつくってみる

## リモコンハードウェア

## Raspbian Stretchのインストール

## 赤外線学習リモコン LIRCをインストール
    pi@raspberrypi:~ $ sudo apt-get update
    pi@raspberrypi:~ $ sudo apt-get install lirc

## コンフィグ設定
    /boot/config.txt
    
    # Uncomment this to enable the lirc-rpi module
    dtoverlay=lirc-rpi:gpio_out_pin=17,gpio_in_pin=18,gpio_in_pull=up


