## 設定方法
参考 http://wiki.ros.org/dynamixel_controllers/Tutorials/ConnectingToDynamixelBus

設定ファイルは
* ```aaa/aaa/aaa.aaa.launch```
* ```aaa/aaa/aaa.aaa/aaa.bbb.launch```
* ```~~.yaml```
である．

注意点としては，
* baud rate. 使用するDynamixelと同じ値にする
* "/dev/ttyUSBX"． ```ls /dev/ttyUSB*```でUSB2Dynamixel(USBの透明コネクタ)が挿してある場所を特定する．
* etc
である．

##制御
###動作確認
[UDを起動する](UDを起動する)で起動している状態で，
```
roslaunch dynamixel_controllers controller_manager.launch
```
でコントローラーを起動し，その後別ターミナルで，
```
ros topic echo motor_states/XXX
```
をして，idやpositionが出力されればOK．**XXXはlaunchファイルの設定によって変わるので注意**

###読み取り
トピック```motor_states/XXX```をsubscribeすればよい

###書き込み
launchファイルを新たに起動する必要がある．
具体的には
```
<launch>
    <!-- Start tilt joint controller -->
    <rosparam file="$(find my_dynamixel_tutorial)/tilt.yaml" command="load"/>
    <node name="tilt_controller_spawner" pkg="dynamixel_controllers" type="controller_spawner.py"
          args="--manager=dxl_manager
                --port pan_tilt_port
                tilt_controller"
          output="screen"/>
</launch>
```
となる．



##トラブルシューティング
* ```/dev/ttyUSBXXX```に権限がないとpermission denyで弾かれるので注意 (XXXは番号)
* USB2Dynamixel(透明コネクタ)の設定スイッチ(TTL,RS486,RS232)が正しい位置にあるか
* Dynamixelに電源供給されているか
* DynamixelのID，Baud Rateは正しいか(Dynamixel Wizardというソフトで調べられます)

##環境構築
**※この設定は事前にされています．OSがクラッシュし，環境の構築が必要になった場合に参考にしてください**

ROSパッケージをインストール
``` 
sudo apt-get install ros-XXXX-dynamixel-motor
```
XXXXはrosのバージョン．
