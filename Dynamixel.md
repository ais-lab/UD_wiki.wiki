
##設定方法
参考 http://wiki.ros.org/dynamixel_controllers/Tutorials/ConnectingToDynamixelBus
###通信関連
```aaa.aaa.launch```が通信関連の設定となる．特に注意する点は
* baud rate. 使用するDynamixelと同じ値にする
* "/dev/ttyUSBX"． ```ls /dev/ttyUSB*```でUSB2Dynamixel(USBの透明コネクタ)が挿してある場所を特定する．

###Dynamixel関連
上記のように，launchファイルのパラメータを変更することで，大体の設定が可能である．


##制御
_値の読み書き，座標変換の話_

##環境構築
**※この設定は事前にされています．OSがクラッシュし，環境の構築が必要になった場合に参考にしてください**
ROSパッケージをインストール
``` 
sudo apt-get install ros-XXXX-dynamixel-motor
```
XXXXはrosのバージョン．
[UDを起動する](UDを起動する)で

動作確認する場合は，
```
roslaunch dynamixel_controllers controller_manager.launch
```
でコントローラーを起動し，その後別ターミナルで，
```
ros topic echo motor_states/dxl_tty1
```
をして，idやpositionが出力されればOK．
ただし，launchファイル内で，
* 読みとるidの範囲が指定されている(id 1~30まで)
* baud rateが指定(1000000)されている
* USBのポートが指定されている(/dev/ttyUSB0 など, ```ls /dev/ttyUSB*```などで挿しているポートは調べられる)

ので注意．
また，```/dev/ttyUSB0```に権限がないとpermission denyで弾かれるので注意．
