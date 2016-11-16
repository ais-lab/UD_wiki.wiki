UDのシステムを構築しているROSとROS Bridgeについて簡単に説明します．
詳しい説明は公式wikiなどを参考にしてください．

UDの機能を利用する方法としては，ROSと直接連携する方法と，ROS Bridgeを用いて間接的に制御する方法があります．

##ROSの通信
* NodeはTopic(データパス)に対してMessageをPublish(配信)，Subscribe((購読)している

###Topicの確認方法

##ROS Bridgeによる通信
ROS BridgeはROSパッケージであり，JSON形式のデータをやりとりすることで，ROSと通信ができます．
ROS側でサーバを立てて，そこに接続する形となります．
TCP，UDP，websocketが対応しています．

[http://wiki.ros.org/rosbridge_suite](http://wiki.ros.org/rosbridge_suite)

つまり，通信ができる環境，機能があれば，OSやハードウェアに関係なくUDと通信できるようになります．
例えば，スマートフォンからでもUDが制御可能となります．

###ROS側に命令を送信する
送るデータはこのようなものです
```
{ "op": "publish",
  "topic": "/cmd_vel",
  "type": "geometry_msgs/Twist"
}
```
topic `/cmd_vel`に対してmessage `geometry_msgs/Twist` をpublish(配信)しています

###ROS側からデータを受信する
```
{ "op": "subscribe",
  "topic": "/cmd_vel",
  "type": "geometry_msgs/Twist"
}
```
