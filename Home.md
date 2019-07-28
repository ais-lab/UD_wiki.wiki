# Ubiquitous Display Wiki
AIS研究室で開発されているUbiquitous Displayの開発用Wikiです．  
利用方法，開発方法は右側のサイドバーのリンク先に記載されています．

<div align="center">
<img src="https://github.com/ais-lab/UD_wiki/blob/master/images/ud.png" width="70px" />
</div>

## Ubiquitous Displayとは
Ubiquitous Display(**UD**)とは、自律移動台車上にパンチルト機構を持つプロジェクタを搭載することで、どのような場所にでも情報を投影することが可能なロボットである。
![UD](https://github.com/ais-lab/UD_wiki/wiki/images/ud.png)

## 開発環境構築
UDは2017年から Robot Operating System([ROS](http://wiki.ros.org/)) を用いて開発しています．
初めてUDを使う，開発する人は[開発環境の構築](開発環境の構築)をご覧ください．
また，右のメニューの「準備」に全て目を通してください．

## UDがプラットフォームとして提供する具体的な機能
UDを使ってアプリケーションを実装する開発者向けに、UDが提供できる機能は，
* パンチルト機構を用いて，プロジェクタとKinectを任意の姿勢に変更できる
* 目的地の座標を与えるだけでそこまで自律的に移動させることができる

です．

これらの機能はROSが稼働している端末以外でも，ROS Bridgeを利用することで，様々なOSや端末から利用することが可能です。
詳しくは[ROSとROS Bridgeのチュートリアル](ROSとROS Bridgeのチュートリアル)を参考にしてください。
