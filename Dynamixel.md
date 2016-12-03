参考 
* ROS 
 * http://wiki.ros.org/dynamixel_controllers/Tutorials/ConnectingToDynamixelBus
* Dynamixel 
 * http://support.robotis.com/jp/product/dynamixel/mx_series/mx-64.htm

##Pan-Tilt機構
プロジェクタの姿勢を変形させるための機構．横と縦の首振り(pan, tilt)が可能である．二つのDynamixelにより実現されている．

panは360度回転可能であるが，同一方向に回転し続けると**ケーブルが断線する．**

tiltは正面方向を基準に上に30度，下に90度回転できる．
これを守らないと**Kinectが破壊される．**
さらに，panが向いている方向によっては，本体が邪魔になり投影映像が欠ける状況が発生する．

具体的なDynamixelの値は
* pan
 * 正面方向 : 3072
 * 制限 : 0 ~ 4095
* tilt
 * 正面方向 ： 2048
 * 制限 :2389(上方向に30度) ~ 3072(下方向に90度)
である．

## 設定方法
**下記に記載されているソースはあくまでサンプルです．最新版をリポジトリ内で参考にすること**

設定ファイルは
* ```launch/start_dynamixel.launch```
* ```config/pantilt.yaml```
* ```launch/pantilt_dxl_manager.launch```
* ```launch/pantilt_dxl_controller.launch```
* ```launch/pantilt_dxl_joint_state_publisher.launch```

である．

##start_dynamixel.launch
後で説明するlaunchファイルをまとめて起動するためのlaunchファイル．
ファイル名変更や起動ファイルを追加する場合は，このファイルを変更する必要がある．

###pantilt.yaml
使用するDynamixelのidや関節の制御範囲を指定するファイル．
一つのDynamixelにつき，一つのコントローラを用意する必要がある．
例えば二つのDynamixelを制御したければ，
```
pan_controller:
    controller:
        package: dynamixel_controllers
        module: joint_position_controller
        type: JointPositionController
    joint_name: pan_joint
    joint_speed: 2.0
    motor:
        id: 3
        init: 512
        min: 0
        max: 2048

tilt_controller:
    controller:
        package: dynamixel_controllers
        module: joint_position_controller
        type: JointPositionController
    joint_name: tilt_joint
    joint_speed: 2.0
    motor:
        id: 4
        init: 512
        min: 0
        max: 2048
```
のようにする必要がある．ここでのコントローラー名(pan_controller)は，後にlaunchファイルで使用する．

###pantilt_dxl_manager.launch
USBとDynamixelとの通信をするノードを起動するlaunchファイル．例としては，
```
<launch>
    <node name="dynamixel_manager" pkg="dynamixel_controllers" type="controller_manager.py" required="true" output="screen">
        <rosparam>
            namespace: dxl_manager
            serial_ports:
                pan_tilt_port:
                    port_name: "/dev/ttyUSB0"
                    baud_rate: 1000000
                    min_motor_id: 1
                    max_motor_id: 25
                    update_rate: 20
        </rosparam>
    </node>
</launch>
```
となる．

特に注意して設定する値としては，
* baud_rate : 使用するDynamixelと同じ値にする
* port_name : ```ls /dev/ttyUSB*```でUSB2Dynamixelが挿してある場所を特定し，その場所を記述する．

である．

###pantilt_dxl_controller.launch
上記で起動したノードを用いて，Dynamixelの制御用ノードを起動するlaunchファイル．使用するDynamixelの数だけノードを起動する必要がある．例としては，
```
<launch>
    <rosparam file="../config/pantilt.yaml" command="load"/>
    <node name="pan_controller_spawner" pkg="dynamixel_controllers" type="controller_spawner.py"
          args="--manager=dxl_manager
                --port pan_tilt_port
                pan_controller"
          output="screen"/>

    <node name="tilt_controller_spawner" pkg="dynamixel_controllers" type="controller_spawner.py"
          args="--manager=dxl_manager
                --port pan_tilt_port
                tilt_controller"
          output="screen"/>
</launch>
```
となる．注意点としては
* ```rosparam file="XXXXXX/pantilt.yaml"``` ： yamlファイルを指定
* args内```--manager``` : pantilt_dx_controller_manager.launchのnamespaceと同じにする
* args内```--port pantilt_port``` : ud_dxl_manager.launchで指定したポート名と同じにする
* args内```pan_contorller```(最後のパラメータ) : .yaml内のcontroller名と同じ

###pantilt_dxl_joint_state_publisher.launch
tf(座標管理)を利用するために必要なノードを起動するためのlaunchファイルである．

上記で使用している```dynamixel_motor```のノードは```dynamixel_msgs/JointState```型のmessageをpublishしているが，
tfに対応しているmessageは```sensor_msgs/JointState```である．
つまり、変換が必要になるため、このlaunchファイルで変換用のノードを起動している．

```
<?xml version="1.0"?>
<launch>
    <!-- Start the Dynamixel Joint States Publisher -->
    <node name="dynamixel_joint_states_publisher" pkg="ubiquitous_display" type="dynamixel_joint_state_publisher.py" output="screen">
        <rosparam>
            joint_controllers: ['pan_controller', 'tilt_controller']
       </rosparam>
   </node>
</launch>
```

##利用方法
事前に```sudo chmod 6666 /dev/ttyUSB*```（*は自分で調べること）でUSBの読み書き権限を取得しておく必要がある

[UDを起動する](UDを起動する)で電源を供給している状態で，以下のコマンドを実行し、ノードを起動する．
```
roslaunch pantilt_dx_controller_manager.launch &
roslaunch pantilt_dx_controller_joint.launch &
```
順番はmanagerが先である．
###動作確認
```
rostopic echo /motor_states/pan_tilt_port
```
をして，idやpositionが出力されれば接続は正常にされている．```pan_tilt_port```はlaunchファイルの設定によって変わるので注意

###データ受信
動作確認のように，motor_states/XXXをsubscribeすれば**一応**データは取得できる．
しかし，このままではパースの必要や座標変換などに支障があるため，別の方法を記載する．

topic```XXXX/state```をsubscribeする．
例えば，
```
rostopic echo /pan_controller/state
```
でid＝4のDynamixelのデータの内容を確認できる．

###命令送信
topic```XXXX/command```に対してmessage```std_msgs/Float64```を送ると動作する．ただし単位は**ラジアン**なので注意．
XXXXXはccc.yamlで指定したcontroller名が入る．
ud_pantilt.yamlの例だと，
```
rostopic pub -1 /tilt_controller/command std_msgs/Float64 -- 1.5
```
をするとid=3のDynaxmielがファイルで指定したデフォルト位置から1.5ラジアン分だけ動く．なお，-1は一回のみ送信するオプションである．

###座標変換
_あとで書きます_

##トラブルシューティング
* ```/dev/ttyUSB*```に権限がないとpermission denyで弾かれるので注意 (*は番号)
  * 解決策 ： ```sudo chmod 6666 /dev/ttyUSB*```
* USB2Dynamixel(透明コネクタ)の設定スイッチ(TTL,RS486,RS232)が正しい位置にあるか
* Dynamixelに電源供給されているか
* DynamixelのID，Baud Rateは正しいか(Dynamixel Wizardというソフトで調べられます)
* launchファイル内のargsのmanager,conrtollerの名称が正しいか
* ノードが本当に立ち上がっているかを```rostopic list```で確認してみる

##環境構築
**※この設定は事前にされています．OSがクラッシュし，環境の構築が必要になった場合に参考にしてください**

ROSパッケージをインストール
``` 
sudo apt-get install ros-XXXX-dynamixel-motor
```
XXXXはrosのバージョン．

次に，
```
git clone https://github.com/RobotRose/dynamixel_joint_state_publisher
```
をしてdynamixel_joint_state_publisherをubiquitous_displayと同じディレクトリに配置する．
```
rospack find dynamixel_joint_state_publisher
```
でフルパスが表示され，Errorと出力されなければOK．

