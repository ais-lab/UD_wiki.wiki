##入っている(べき)ソフトウェア
* ROS
 * ros-indigo-youbot-driver
 * ros-indigo-joystick-drivers ※
 * ros-indigo-teleop-twist-joy ※
* ROS - git clone経由
 *  teleop_youbot ※ (https://github.com/resibots/teleop_youbot)

※joypad(gamepad)操作用．

##必要な設定

###通信
* ipアドレス : 192.168.100.40
* 無線はGUIで設定しています(```/etc/networl/interfaces```を弄っていない)
 * GUIと```interfaces```の両方で設定すると競合しておかしくなるので注意

###ROS関連
全体システム制御用のNUCと通信するために以下の設定が必要

* ```~/.bashrc```

ROS関連のコマンドを叩いたり，～～が可能となる．
```
##############################################3
# for ROS
##############################################3
source /opt/ros/indigo/setup.bash
source ~/catkin_ws/devel/setup.bash
alias cw='cd ~/catkin_ws'
alias cs='cd ~/catkin_ws/src'
alias cm='cd ~/catkin_ws && catkin_make'

# export YOUBOTDIR=/home/youbot/youbot_driver

# rosという文字列を含むプロセスをkillする
alias roskillall='sh ~/roskillall.sh'

# RVizを開くための環境変数の設定
export LIBGL_ALWAYS_SOFTWARE=1
```