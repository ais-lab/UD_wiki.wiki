##入っている(べき)ソフトウェア
* ROS
 * **youbot driver**
 * ROS Bridge
 * Hokuyo XXXXX

##重要ファイルの場所
* 起動時シェルスクリプト
 * _パスをここにかく_
 * `何をするのか，何のためにあるのか` 
 * あああああ
_スクリプト貼ってもいいのかもしれない_

##環境設定
```
sudo apt-get install ros-indigo-youbot-driver
```
してパッケージをインストールする．
動作確認する場合は，```roscore```している状態で，
```
roslaunch youbot_driver_ros_interface youbot_driver.launch
```
を立ち上げる．次に，別のターミナルを立ち上げて，
```
rosrun youbot_driver_ros_interface youbot_keyboard_teleop.py
```
をする．起動に成功すれば，キーボード操作でyoubotを操作できる．
エラーが出る場合は，[youbotを利用する#トラブルシューティング](youbotを利用する#トラブルシューティング)を参考にしてください．

###公式OSを使用する場合
[youbot store](http://www.youbot-store.com/developers/software/operating-systems/remastered-ubuntu-linux?c=24)
にUbuntuのISOが配布されている(DLに登録が必要だが適当な捨てアドでOK)．
特徴としては，最初からROSとyoubot用のROSパッケージが入っていることである．

しかし，追加設定が必要な部分がある，OSが古い(12.04，2016年時点)などからイマイチである．
パッケージのインストールもapt-getで普通にできるので，公式OSにこだわる必要はないと思われる．
仮にOSを入れ直すなら，バージョンが新しいOS，ROSを入れるべきだろう．

ROSは入っているが，ROSパッケージをインストールするための設定はされていないので
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu precise main" > /etc/apt/sources.list.d/ros-latest.list'
```
して(※ preciseはUbutnu 12.04につけられたバージョン名．OSのバージョンに合わせて適宜変更してください)
```
wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
```
しないと，ros関連のパッケージをapt-getできないっぽい．
つまり，ROS installのチュートリアルの部分をしないとダメ．

これをしないと例えば，
```
sudo apt-get install ros-hydro-rosbridge-suite
```
ができない．