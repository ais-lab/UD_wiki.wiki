##設定方法

##利用方法

※以下の話はホームディレクトリにrtabmapをインストールしていることを前提に話を進めます．

* ROSを介さずにKinect_v1を使って3次元再構成する方法（参考ページ：https://github.com/introlab/rtabmap/wiki/Kinect-mapping ）
 * Kinect_v1をPCに接続する． 
 * ホームディレクトリで`rtabmap`を実行する．
 * 開かれたウィンドウの左上のカメラのアイコンから使うカメラの種類を選択する（今回はKinect_v1を選択する．）．
 * スタートボタンをクリックし3次元再構成を開始する．

* ROSを介してKinect_v2を使って3次元再構成する方法（参考ページ：http://wiki.ros.org/rtabmap_ros/Tutorials/HandHeldMapping ）
 * Kinect_v2をPCに接続する． 
 * 以下のコマンドを実行する．
```
roslaunch kinect2_bridge kinect2_bridge.launch publish_tf:=true
roslaunch rtabmap_ros rgbd_mapping.launch rtabmap_args:="--delete_db_on_start"
roslaunch rtabmap_ros rgbd_mapping_kinect2.launch resolution:=qhd
```

##トラブルシューティング

##環境構築
**※この設定は事前にされています．OSがクラッシュし，環境の構築が必要になった場合に参考にしてください**
