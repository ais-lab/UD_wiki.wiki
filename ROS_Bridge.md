## 設定方法
参考 http://wiki.ros.org/rosbridge_suite

ちなみにhydroでは動かなかった．

設定ファイルは
* ```ccc/rosbridge_tcp.launch```

である．**特別な通信設定をする場合以外に触る必要はない．**
ファイル内ではポート番号やタイムアウトの時間などが設定できる．
デフォルトのポート番号は**9090**であり，UDもそれを使用している．

##利用方法
**3通りある**
```
roslaunch rosbridge_server rosbridge_tcp.launch
roslaunch rosbridge_server rosbridge_udp.launch
roslaunch rosbridge_server rosbridge_websocket.launch
```

##トラブルシューティング
* 通信できない
 * ポート番号の確認

##環境構築
**※この設定は事前にされています．OSがクラッシュし，環境の構築が必要になった場合に参考にしてください**

ROSパッケージをインストール
``` 
sudo apt-get install ros-XXXX-rosbridge-server
```
XXXXはrosのバージョン．

###動作確認
_どうするのがいいのでしょうか？_
