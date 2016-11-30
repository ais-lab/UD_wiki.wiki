参考 http://wiki.ros.org/rosbridge_suite

ちなみにhydroでは動かなかった．

## 設定方法
設定ファイルは
* ```ccc/rosbridge_tcp.launch```

である．**特別な通信設定をする場合以外に触る必要はない．**
ファイル内ではポート番号やタイムアウトの時間などが設定できる．
デフォルトのポート番号は**9090**であり，UDもそのポート番号を使用している．

##利用方法
以下のコマンドを実行してノードを起動する
```
roslaunch rosbridge_server rosbridge_tcp.launch　&
```
その後の方法は[ROSとROS Bridgeのチュートリアル](https://github.com/ais-lab/UD_wiki/wiki/ROS%E3%81%A8ROS-Bridge%E3%81%AE%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB)を参考にしてください

###動作確認
以下のコマンドを実行
```
rosrun turtlesim turtlesim_node
```
その後、
_あとで書きます_

##トラブルシューティング
* 通信できない
 * ポート番号の確認
 * ネットワークが死んでいないか

##環境構築
**※この設定は事前にされています．OSがクラッシュし，環境の構築が必要になった場合に参考にしてください**

ROSパッケージをインストール
``` 
sudo apt-get install ros-XXXX-rosbridge-server
```
XXXXはrosのバージョン．
