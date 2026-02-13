# DRL-VO: 使用速度障碍学习在拥挤动态场景中导航

我们的论文《DRL-VO: 使用速度障碍学习在拥挤动态场景中导航》（[IEEE Transactions on Robotics (T-RO) 2023](https://doi.org/10.1109/TRO.2023.3257549)，[arXiv](https://arxiv.org/pdf/2301.06512.pdf)）的实现代码。
本仓库包含DRL-VO代码，用于在其[3D人机交互Gazebo模拟器](https://github.com/TempleRAIL/pedsim_ros_with_gazebo)中训练和测试DRL-VO控制策略。
请注意，此开源版本代码直接使用来自Gazebo模拟器的精确行人信息，而不是像论文中那样使用YOLO&MHT流程（由于MHT跟踪器中某些商业库的许可限制），这导致训练结果有所不同。
视频演示可在[多媒体展示](https://www.youtube.com/watch?v=KneELRT8GzU&list=PLouWbAcP4zIvPgaARrV223lf2eiSR-eSS&index=2&ab_channel=PhilipDames)中找到。
以下两个GIF展示了我们的DRL-VO控制策略在模拟和现实世界中的导航效果。
* 模拟环境：
![simulation_demo](demos/1.simulation_demo.gif "simulation_demo")
* 现实世界：
![hardware_demo](demos/2.hardware_demo.gif "hardware_demo")

## 新闻：
ROS2 Humble部署版本可在 ["arena-competition-icra2025-drl-vo"](https://github.com/TempleRAIL/drl_vo_nav/tree/humble/nav2py_drl_vo) 获取。

## 引言：
我们的DRL-VO控制策略是一种新颖的基于学习的控制策略，具有对新环境的强大泛化能力，使移动机器人能够自主地在充满静态障碍物和密集人群的空间中导航。该策略使用独特的数据输入组合来生成期望的转向角和前进速度：激光雷达数据的短历史记录、附近行人的运动学数据以及一个子目标点。该策略在强化学习环境中进行训练，使用包含基于速度障碍的新颖项的奖励函数，引导机器人主动避开行人并向目标移动。该DRL-VO控制策略在一系列高达55名行人的3D模拟实验以及大量使用配备2D Hokuyo激光雷达和ZED立体相机的turtlebot2机器人的硬件实验中进行了测试。此外，我们的DRL-VO控制策略在ICRA 2022 BARN挑战赛的模拟比赛中获得第1名，并在最终物理比赛中获得第3名，该挑战赛使用Jackal机器人在高度受限的静态环境中进行测试。它还在2025 ICRA Arena挑战赛的社会导航基准测试中排名第1。ICRA 2022 BARN挑战赛的部署代码可在["nav-competition-icra2022-drl-vo"](https://github.com/TempleRAIL/nav-competition-icra2022-drl-vo)获取。
2025 ICRA Arena挑战赛的部署代码可在["arena-competition-icra2025-drl-vo"](https://github.com/TempleRAIL/drl_vo_nav/tree/humble/nav2py_drl_vo)获取。
![DRL-VO Architecture](demos/4.fig_drl_vo_architecture.svg "drl_vo_architecture")

## 环境要求：
* Ubuntu 20.04
* ROS-Noetic
* protobuf 3.20.0
* Python 3.8.5
* Pytorch 1.7.1
* Tensorboard 2.4.1
* Gym 0.18.0
* Stable-baseline3 1.1.0

## 安装：
本包需要以下软件包：
* [robot_gazebo](https://github.com/TempleRAIL/robot_gazebo)：包含用于turtlebot2导航的自定义配置文件和地图。
* [pedsim_ros_with_gazebo](https://github.com/TempleRAIL/pedsim_ros_with_gazebo)：我们基于[pedsim_ros](https://github.com/srl-freiburg/pedsim_ros)定制的3D人机交互Gazebo模拟器。
* [turtlebot2 packages](https://github.com/zzuxzt/turtlebot2_noetic_packages)：ROS noetic上的turtlebot2软件包。

可选软件包：
* [darknet_ros_with_pose](https://github.com/TempleRAIL/darknet_ros_with_pose.git)：我们定制的YOLO_V3检测器，包含物体物理位置测量。

我们提供两种在Ubuntu 20.04上安装DRL-VO导航软件包的方法：
1) 在您的PC上独立安装；
2) 直接使用[预创建的singularity容器](https://doi.org/10.5281/zenodo.7679658)（无需配置环境）。

### 1) 在PC上独立安装：
1. 按照[ROS安装文档](http://wiki.ros.org/noetic/Installation/Ubuntu)安装ROS Noetic。
2. 安装所需的学习相关包：
```
sudo apt-get install python-is-python3
pip install protobuf==3.20.0
pip install torch==1.7.1+cu110 -f https://download.pytorch.org/whl/torch_stable.html
pip install gym==0.18.0 pandas==1.2.1
pip install stable-baselines3==1.1.0
pip install tensorboard==2.4.1 psutil cloudpickle
```
3. 安装Turtlebot2 ROS软件包：
```
sudo apt-get install ros-noetic-move-base*
sudo apt-get install ros-noetic-map-server*
sudo apt-get install ros-noetic-amcl*
sudo apt-get install ros-noetic-navigation*
sudo apt-get install ros-noetic-ecl-threads
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
wget https://raw.githubusercontent.com/zzuxzt/turtlebot2_noetic_packages/master/turtlebot2_noetic_install.sh
chmod +x turtlebot2_noetic_install.sh 
sudo sh turtlebot2_noetic_install.sh 
```
4. 安装DRL-VO ROS导航软件包：
```
cd ~/catkin_ws/src
git clone https://github.com/TempleRAIL/robot_gazebo.git
git clone https://github.com/TempleRAIL/pedsim_ros_with_gazebo.git
git clone https://github.com/TempleRAIL/drl_vo_nav.git
cd ..
catkin_make
source ~/catkin_ws/devel/setup.sh
```

### 2) 使用singularity容器：所有必需的软件包均已安装
1. 安装singularity软件：
```
cd ~
wget https://github.com/sylabs/singularity/releases/download/v3.9.7/singularity-ce_3.9.7-bionic_amd64.deb
sudo apt install ./singularity-ce_3.9.7-bionic_amd64.deb
```
2. 下载预创建的["drl_vo_container.sif"](https://doi.org/10.5281/zenodo.7679658)到家目录。

3. 安装DRL-VO ROS导航软件包：
```
pip install protobuf==3.20.0 
cd ~
singularity shell --nv drl_vo_container.sif
source /etc/.bashrc
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
git clone https://github.com/TempleRAIL/robot_gazebo.git
git clone https://github.com/TempleRAIL/pedsim_ros_with_gazebo.git
git clone https://github.com/TempleRAIL/drl_vo_nav.git
cd ..
catkin_make
source ~/catkin_ws/devel/setup.sh
```

4. 按ctrl + D退出singularity容器。

## 使用方法：
### 在PC上运行：
* 在桌面环境训练（带GUI）：训练好的模型和日志文件将存储在"~/drl_vo_runs"
```
roscd drl_vo_nav
cd ..
sh run_drl_vo_policy_training_desktop.sh ~/drl_vo_runs
```
* 在服务器上训练（无GUI）：训练好的模型和日志文件将存储在"~/drl_vo_runs"
```
roscd drl_vo_nav
cd ..
sh run_drl_vo_policy_training_server.sh ~/drl_vo_runs
```
* 在桌面环境进行推理（导航）：
```
roscd drl_vo_nav
cd ..
sh run_drl_vo_navigation_demo.sh
```
然后您可以在Rviz上使用"2D Nav Goal"按钮为机器人设置随机目标，如下图所示：
![sending_goal_demo](demos/3.sending_goal_demo.gif "sending_goal_demo")

### 在singularity容器上运行：
* 在桌面环境训练（带GUI）：训练好的模型和日志文件将存储在"~/drl_vo_runs"
```
cd ~
singularity shell --nv drl_vo_container.sif
source /etc/.bashrc
source ~/catkin_ws/devel/setup.sh
roscd drl_vo_nav
cd ..
sh run_drl_vo_policy_training_desktop.sh ~/drl_vo_runs
```
* 在服务器上训练（无GUI）：训练好的模型和日志文件将存储在"~/drl_vo_runs"
```
cd ~
singularity shell --nv drl_vo_container.sif
source /etc/.bashrc
source ~/catkin_ws/devel/setup.sh
roscd drl_vo_nav
cd ..
sh run_drl_vo_policy_training_server.sh ~/drl_vo_runs
```
* 在桌面环境进行推理（导航）：
```
cd ~
singularity shell --nv drl_vo_container.sif
source /etc/.bashrc
source ~/catkin_ws/devel/setup.sh
roscd drl_vo_nav
cd ..
sh run_drl_vo_navigation_demo.sh
```
然后您可以在Rviz上使用"2D Nav Goal"按钮为机器人设置随机目标，如下图所示：
![sending_goal_demo](demos/3.sending_goal_demo.gif "sending_goal_demo")

