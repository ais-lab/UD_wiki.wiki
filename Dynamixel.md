##環境構築
ROSパッケージをインストール
``` 
sudo apt-get install ros-XXXX-dynamixel-motor
```
* USB2Dynamixel(透明コネクタ)経由で動作する．もちろん電源も供給すること．

動作確認する場合は，
```
roslaunch dynamixel_controllers controller_manager.launch
```
でコントローラーを起動し，その後別ターミナルで，
```
ros topic echo motor_states/dxl_tty1
```
をして，idやpositionが出力されればOK．
ただし，launchファイル内で，読みとるidの範囲が指定されていたり(id 1~30まで)，baud rateが指定(1000000)されていたりするので注意すること．

##設定方法



##制御
_値の読み書き，座標変換の話_