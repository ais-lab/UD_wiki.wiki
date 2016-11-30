http://wiki.ros.org/rosbridge_suite

端的にいえば、WindowsからROSトピックの出版・購読を可能にするためのもの。

ROSは基本的には閉じたネットワークであり、トピックを読み書きすることは、ROSのインストールされたマシンからのみ可能である。（TODO: 続きを書け）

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
その後の方法は[[ROSとROS Bridgeのチュートリアル]]を参考にしてください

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
