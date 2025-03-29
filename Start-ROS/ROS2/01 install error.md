## **E: Unable to locate package ros-humble–desktop** 

【[解决方案](https://fishros.org.cn/forum/topic/2955/无法定位软件包)】版本不匹配[ros](https://so.csdn.net/so/search?q=ros&spm=1001.2101.3001.7020)需要22.04

## E: Sub-process /usr/bin/dpkg returned an error code (1)

ubuntu22.04 x86  按照[1.2.1 安装ROS2](https://zhangzhiwei-zzw.github.io/ROS2%E5%AD%A6%E4%B9%A0/ROS2/chapter1/12-ros2an-zhuang/121-an-zhuang-ros2.html)步骤安装，`sudo apt install ros-humble-desktop`遇到问题:

```bash
sudo apt update && sudo apt install curl gnupg lsb-release

sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(source /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

sudo apt update

sudo apt upgrade
```



```bash
sudo apt install ros-humble-desktop
```

正在选中未选择的软件包 ros-humble-desktop。
准备解压 .../780-ros-humble-desktop_0.10.0-1jammy.20250211.1
60146_amd64.deb  ...
正在解压 ros-humble-desktop (0.10.0-1jammy.20250211.160146) 
...
正在选中未选择的软件包 proj-bin。
准备解压 .../781-proj-bin_8.2.1-1_amd64.deb  ...
正在解压 proj-bin (8.2.1-1) ...
在处理时有错误发生：
 /tmp/apt-dpkg-install-MU25M1/212-libdc1394-dev_2.2.6-4_amd6
4.deb
E: Sub-process /usr/bin/dpkg returned an error code (1)

### 1 参照[here](https://blog.csdn.net/u013832707/article/details/113104006)的方案一尝试：no

（这一命令把那些已经解压但是没有被安装的package进行重新配置。在特定的时间中断安装可能会造成这一错误。这一命令尤其适用于安装进程被中断的情况。）不要轻易尝试

```bash
sudo dpkg --configure -a
```

......

Rebuilding /usr/share/applications/bamf-2.index...
在处理时有错误发生：

.......

```bash
sudo apt install ros-humble-desktop
```

正在读取软件包列表... 完成
正在分析软件包的依赖关系树... 完成
正在读取状态信息... 完成                 
ros-humble-desktop 已经是最新版 (0.10.0-1jammy.20250211.160146)。
您也许需要运行“apt --fix-broken install”来修正上面的错误。
下列软件包有未满足的依赖关系：
 libopencv-highgui-dev : 依赖: libdc1394-dev 但是它将不会被安装
E: 有未能满足的依赖关系。请尝试不指明软件包的名字来运行“apt --fix-broken install”(也可以指定一个解决办法)。

```bash
sudo apt --fix-broken install
```

使用'sudo apt autoremove'来卸载它(它们)。
将会同时安装下列软件：
  libdc1394-dev
下列【新】软件包将被安装：
  libdc1394-dev
升级了 0 个软件包，新安装了 1 个软件包，要卸载 0 个软件包，有 6 个软件包未被升级。
有 16 个软件包没有被完全安装或卸载。
需要下载 0 B/116 kB 的归档。
解压缩后会消耗 540 kB 的额外空间。
您希望继续执行吗？ [Y/n] Y
(正在读取数据库 ... 系统当前共安装有 476316 个文件和目录。)
准备解压 .../libdc1394-dev_2.2.6-4_amd64.deb  ...
正在解压 libdc1394-dev:amd64 (2.2.6-4) ...
dpkg: 处理归档 /var/cache/apt/archives/libdc1394-dev_2.2.6-4
_amd64.deb (--unpack)时出错：
 正试图覆盖 /usr/include/dc1394/camera.h，它同时被包含于软件
包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg-deb: 错误: 粘贴 子进程被信号(断开的管道) 终止了
在处理时有错误发生：
 /var/cache/apt/archives/libdc1394-dev_2.2.6-4_amd64.deb
E: Sub-process /usr/bin/dpkg returned an error code (1)

### 2 参照[here](https://blog.csdn.net/u013832707/article/details/113104006)的方案3尝试：no

```bash
sudo apt-get remove --purge ros-humble-desktop
```

正在读取软件包列表... 完成
正在分析软件包的依赖关系树... 完成
正在读取状态信息... 完成                 
您也许需要运行“apt --fix-broken install”来修正上面的错误。
下列软件包有未满足的依赖关系：
 libopencv-highgui-dev : 依赖: libdc1394-dev 但是它将不会被安装
E: 有未能满足的依赖关系。请尝试不指明软件包的名字来运行“apt --fix-broken install”(也可以指定一个解决办法)。



```bash
sudo apt --fix-broken install ros-humble-desktop
```

正在读取软件包列表... 完成
正在分析软件包的依赖关系树... 完成
正在读取状态信息... 完成                 
ros-humble-desktop 已经是最新版 (0.10.0-1jammy.20250211.160146)。
您也许需要运行“apt --fix-broken install”来修正上面的错误。
下列软件包有未满足的依赖关系：
 libopencv-highgui-dev : 依赖: libdc1394-dev 但是它将不会被安装
E: 有未能满足的依赖关系。请尝试不指明软件包的名字来运行“apt --fix-broken install”(也可以指定一个解决办法)。



```bash
sudo apt install  libdc1394-dev
```

使用'sudo apt autoremove'来卸载它(它们)。
下列【新】软件包将被安装：
  libdc1394-dev
升级了 0 个软件包，新安装了 1 个软件包，要卸载 0 个软件包，有 6 个软件包未被升级。
有 16 个软件包没有被完全安装或卸载。
需要下载 0 B/116 kB 的归档。
解压缩后会消耗 540 kB 的额外空间。
(正在读取数据库 ... 系统当前共安装有 476316 个文件和目录。)
准备解压 .../libdc1394-dev_2.2.6-4_amd64.deb  ...
正在解压 libdc1394-dev:amd64 (2.2.6-4) ...
dpkg: 处理归档 /var/cache/apt/archives/libdc1394-dev_2.2.6-4
_amd64.deb (--unpack)时出错：
 正试图覆盖 /usr/include/dc1394/camera.h，它同时被包含于软件
包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg-deb: 错误: 粘贴 子进程被信号(断开的管道) 终止了
在处理时有错误发生：
 /var/cache/apt/archives/libdc1394-dev_2.2.6-4_amd64.deb
E: Sub-process /usr/bin/dpkg returned an error code (1)

### 参照[这个](https://blog.csdn.net/weixin_45885232/article/details/109290570)尝试：yes

```bash
sudo dpkg -i --force-overwrite /var/cache/apt/archives/libdc1394-dev_2.2.6-4_amd64.deb
```

(正在读取数据库 ... 系统当前共安装有 476316 个文件和目录。)
准备解压 .../libdc1394-dev_2.2.6-4_amd64.deb  ...
正在解压 libdc1394-dev:amd64 (2.2.6-4) ...
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/camera.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/capture.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/control.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/conversions.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/dc1394.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/format7.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/iso.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/linux/capture.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/linux/control.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/log.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/register.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/types.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/utils.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/vendor/avt.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/vendor/basler.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/vendor/basler_sff.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/vendor/pixelink.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/include/dc1394/video.h，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/lib/x86_64-linux-gnu/libdc1394.a，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/lib/x86_64-linux-gnu/pkgconfig/libdc1394-2.pc，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
dpkg: 警告: 由于开启了 --force 选项，以下问题被忽略：
dpkg: 警告: 正试图覆盖 /usr/lib/x86_64-linux-gnu/libdc1394.so，它同时被包含于软件包 libdc1394-22-dev:amd64 2.2.5-2.1
正在设置 libdc1394-dev:amd64 (2.2.6-4) ...

```bash
sudo apt-get -f install ros-humble-desktop
```

正在读取软件包列表... 完成
正在分析软件包的依赖关系树... 完成
正在读取状态信息... 完成                 
ros-humble-desktop 已经是最新版 (0.10.0-1jammy.20250211.160146)。
下列软件包是自动安装的并且现在不需要了：

```bash
source /opt/ros/humble/setup.bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```

继续按照[ros install](https://zhangzhiwei-zzw.github.io/ROS2%E5%AD%A6%E4%B9%A0/ROS2/chapter1/12-ros2an-zhuang/121-an-zhuang-ros2.html) 安装
