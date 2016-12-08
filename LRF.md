##デバイス説明
LRF (Laser Range Finder)は(TODO)である．
UDには「Hokuyo UTM-30LX」を二台使用している．

##設定方法

##利用方法

##トラブルシューティング
* LRFノードが立ち上がらない
 * 電源が入っているか確認する
 * 接続されているポートを確認する
* RVizでLRFが取得した点群を表示しようとした時に`For frame [laser]: Fixed Frame [XXX] does not exist`というエラーが出る。
 * 手動で`FixedFrame`を`laser`に変える。