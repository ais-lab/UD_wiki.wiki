# Ubiquitous Display Wiki

AIS研究室で開発されているUbiquitous Displayの開発用Wikiです．  
利用方法，開発方法は右側のサイドバーのリンク先に記載されています．

![youbot](https://github.com/ais-lab/UD_wiki/blob/master/images/youbot.jpg)

## Ubiquitous Displayとは
Ubiquitous Display(**UD**)とは、移動プラットフォーム上にパンチルト機構を持つプロジェクタを搭載することで、どのような場所にでも情報を投影することが可能なロボットである。

## UDがプラットフォームとして提供する具体的な機能
TODO: UDを使ってアプリケーションを実装する開発者向けに、UDが提供できる機能を具体的に列挙せよ。例えば、「目的地の座標を与えるだけでそこまで自律的に移動させることができる」などです。

## UDを構成する部品
* 全体システム制御用コンピュータ (Intel NUC)
* 移動プラットフォーム (KUKA youbot)
 * 内部にコンピュータ(Ubuntu)
* Laser Range Finder(LRF) (Hokuyo UTM-30LX)
* パンチルト機構つきプロジェクタ
 * プロジェクタ
 * サーボモータ (Robotis Dynamixel)
 * 雲台
* Kinect
* 電源関連
 * DC-ACコンバータ (DC100V→AC100V)
 * DC-DCコンバータ (DC100V→DC12V)
