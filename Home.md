# Ubiquitous Display Wiki

AIS研究室で開発されているUbiquitous Displayの開発用Wikiです．  
利用方法，開発方法は右側のサイドバーのリンク先に記載されています．

<img src="https://github.com/ais-lab/UD_wiki/blob/master/images/ud.png" width="100px" />

# Ubiquitous Displayとは
Ubiquitous Display(**UD**)とは、自律移動台車上にパンチルト機構を持つプロジェクタを搭載することで、どのような場所にでも情報を投影することが可能なロボットである。

## （仮）UDがプラットフォームとして提供する具体的な機能
TODO: UDを使ってアプリケーションを実装する開発者向けに、UDが提供できる機能を具体的に列挙せよ。例えば、「目的地の座標を与えるだけでそこまで自律的に移動させることができる」などです。

# インストール方法
[ubiquitous_display ROSパッケージ](https://github.com/ais-lab/ubiquitous_display)のインストール方法を説明します。

## 推奨環境
* OS: Ubuntu 14.04 (Trusty)
* ROS Indigo

## ROS開発環境の構築
まず [ROS Indigo の Ubuntu へのインストール](http://wiki.ros.org/ja/ROS/Tutorials/InstallingandConfiguringROSEnvironment) に従って、ROS　Indigoをフルインストールし、catkin開発環境を準備する必要があります。
* ROSのインストール手順中の **「sources.listを設定する」** では **「Ubuntu 14.04 (Trusty)」** のほうを実行してください。また、 **「4種類のデフォルト構成」** のうち **「すべてのデスクトップ環境のインストール」** のほうを実行してください。

## ubiquitous_displayパッケージのインストール

インストールの手順は、Github上のリポジトリをダウンロードし、catkin開発用のディレクトリに配置して `catkin_make` するという流れです。具体的には以下のコマンドを実行してください。

```
cd ~/catkin_ws/src
git clone https://github.com/ais-lab/ubiquitous_display
git clone https://github.com/RobotRose/dynamixel_joint_state_publisher
git clone https://github.com/resibots/teleop_youbot
cd ~/catkin_ws/
catkin_make
rospack profile
rosdep update
rosdep install ubiquitous_display
```

次に、正しくインストールされているかどうかを確認してみましょう。
```
rospack find ubiquitous_display
```
を実行したときに、
```
/home/USER_NAME/catkin_ws/src/ubiquitous_display
```
と表示されたなら、インストールに成功しています（実際には `USER_NAME` はあなたのユーザ名になります）。

##その他の準備

###Ubuntu in NUC
(TODO:dynamixelの読み書き権限が必要)

###Ubuntu in youbot
初期状態では，管理者の状態でないと`youbot_driver_ros_interface`を起動することができないので，以下のコマンドを実行しておく．
```
sudo setcap cap_net_raw+ep /opt/ros/indigo/lib/youbot_driver_ros_interface/youbot_driver_ros_interface
sudo ldconfig /opt/ros/indigo/lib
```

# UDを構成する部品
* 全体システム制御用コンピュータ (Intel NUC)
* 移動プラットフォーム (KUKA youbot)
 * 内部にコンピュータ(Ubuntu)
* Laser Range Finder(LRF) (Hokuyo UTM-30LX)
* パンチルト機構つきプロジェクタ
 * プロジェクタ
 * サーボモータ (Robotis Dynamixel MX-64)
 * 雲台
* Kinect
* 電源関連
 * DC-ACコンバータ (DC100V→AC100V)
 * DC-DCコンバータ (DC100V→DC12V)
