##概要
KUKA社の全方向移動ロボット．公式Wikiに大抵のことは載っている．公式PDFマニュアルもあるが，古い情報が載っている(特にROS関連)ので注意すること．
* http://www.youbot-store.com/wiki/index.php/Main_Page

内部にPCを搭載している．横の蓋を開けると映像出力が出てきたり，USBポートが隠れていたりする．
ただし，性能があまり良くないので，移動に特化させるべき．例えばSLAMは別のPCで行ったほうがよい．

研究室独自仕様として，**非常停止ボタン**が搭載されている．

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

##トラブルシューティング
* 非常停止ボタンが押されている
* ```motor on```していない([UDを起動する](UDを起動する)を参照)
* ノード```youbot_driver_ros_interface```が起動していない

シェルスクリプトでPC起動時に起動しているはずですが，起動していない場合は
```
roslaunch youbot_driver_ros_interface youbot_driver.launch
```
で起動できます．
* 設定ファイル

##環境設定(参考)
**※この設定は事前にされています．OSがクラッシュし，環境の構築が必要になった場合に参考にしてください**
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
エラーが出る場合は，トラブルシューティングを参考にしてください．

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