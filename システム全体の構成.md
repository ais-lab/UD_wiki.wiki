
## 接続関係
***ネットワークはGUIのツールで設定しています(/etc/network/interfacesを弄っていない)***

### Ubuntu in Intel NUC
* ネットワーク
    * ipアドレス : 192.168.100.42
* USB
    * USB2Dynamiel(透明コネクタ,Dynamixel用)
    * LRF2台

### Ubuntu in youbot
* ネットワーク
    * ipアドレス : 192.168.100.40

### Windows in Intel NUC
* ネットワーク
    * ipアドレス : 192.168.100.41

## トラブルシューティング
* 無線LANに接続しているのに，インターネットに接続できない(```ping 192.168.100.1```が通らない)
    * 再起動してみてください
    * NUCの内部無線モジュールは，熱に弱いためかしょっちゅう切れます．USBの外付け無線子機を装着すると改善されます

----
# 環境構築法
事前に両方ともROSのインストール，ubiquitous_displayパッケージ，その他必要なパッケージがインストールされている必要があります．
ROSとubiquitous_displayパッケージのインストールは[todo](todo)を，必要なパッケージは各機能のページを参考にしてください．

## Ubuntu in NUC
(TODO:dynamixelの読み書き権限が必要， USBの挿す位置によって/dev/ttyUSB*が変わる)

## Ubuntu in youbot
初期状態では，管理者の状態でないと`youbot_driver_ros_interface`を起動することができないので，以下のコマンドを実行しておく．
```
sudo setcap cap_net_raw+ep /opt/ros/indigo/lib/youbot_driver_ros_interface/youbot_driver_ros_interface
sudo ldconfig /opt/ros/indigo/lib
```
***一回するだけでよい***．次回起動時にも設定が保存されている．

youbot側でRvizを起動するためには`~/.bashrc`に以下の行を追加する．
```
export LIBGL_ALWAYS_SOFTWARE=1 # RVizを開くための環境変数の設定
```