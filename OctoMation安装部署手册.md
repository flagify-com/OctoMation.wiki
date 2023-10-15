- [安装要求](#安装要求)
  - [硬件要求](#硬件要求)
  - [操作系统及软件要求](#操作系统及软件要求)
  - [网络要求](#网络要求)
  - [环境检查](#环境检查)
    - [查看磁盘分区及空间使用情况](#查看磁盘分区及空间使用情况)
    - [检查防火墙firewalld的运行状态](#检查防火墙firewalld的运行状态)
- [安装步骤](#安装步骤)
  - [在线安装（方案一）](#在线安装方案一)
  - [离线安装（方案二）](#离线安装方案二)
- [首次登录OctoMation](#首次登录octomation)
  - [修改默认密码](#修改默认密码)
  - [导入许可文件](#导入许可文件)
- [安装部署常见问题](#安装部署常见问题)
  - [/opt所属的磁盘空间不够](#opt所属的磁盘空间不够)
  - [安装时未开启防火墙服务，导致安装失败](#安装时未开启防火墙服务导致安装失败)
  - [shakespeare-executor启动较慢，之后显示安装失败错误信息](#shakespeare-executor启动较慢之后显示安装失败错误信息)

# 安装要求
## 硬件要求
* CPU：4核+
* 指令架构：X86_64
* 内存：8GB+
* 硬盘：300GB+  **（默认安装在Linux系统的/opt目录）**

## 操作系统及软件要求
* 操作系统：**Redhat/Centos 7.x/8.X**
* Docker版本：不低于20.10.12
* Docker-compose版本：不低于1.29.2
* 系统防火墙`firewalld`需要处于运行状态

如系统未安装Docker或Docker-compose，安装脚本将自动在线安装。

***务必使用干净、未安装其他软件的新系统环境安装OctoMation！！！***


## 网络要求

因安装过程需要从互联网yum源服务器获取容器镜像等文件，请确保安装的主机能够访问互联网。

> 💡为保证安装过程顺利，强烈建议CN用户使用国内镜像源(yum、docker等)进行安装。

## 环境检查

### 查看磁盘分区及空间使用情况

执行命令`df -h`即可查看`/`和`/opt`的存储空间情况，确保`/opt`空间足够！

```bash
root@iZj6ce5tnbjr6kx5xz180xZ:~# df -h
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           729M  988K  728M   1% /run
/dev/vda3       197G  2.3G  187G   2% /
tmpfs           3.6G     0  3.6G   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
/dev/vda2       197M  6.1M  191M   4% /boot/efi
tmpfs           729M  4.0K  729M   1% /run/user/1000
```

### 检查防火墙firewalld的运行状态

执行命令`firewall-cmd --state`确认`firewalld`正在运行

```bash
[root@iZj6ce5tnbjr6kx5xz180xZ ~]# firewall-cmd --state
running
```

如果没有启用，请自行安装`firewalld`并启用。

> 注意，启动防火墙前，别忘了开放SSH端口，防止自己掉线！


# 安装步骤

考虑到CN用户的网络质量，强烈建议使用方案二：离线安装。

## 在线安装（方案一）
下载[OctoMation安装文件octomation_community_docker_install_<version>.sh](https://github.com/flagify-com/OctoMation/blob/6c0317e38cf5b97daf323d034ccd7057684b3fd0/octomation_community_docker_install_1.0.0.sh)到目标服务器，以`root`身份执行安装：

```bash
# 默认安装
curl -o octomation_install.sh https://raw.githubusercontent.com/flagify-com/OctoMation/main/octomation_community_docker_install_1.0.0.sh && \
chmod +x octomation_install.sh && \
./octomation_install.sh

# 网络加速版
curl -o octomation_install.sh https://ghproxy.com/https://raw.githubusercontent.com/flagify-com/OctoMation/main/octomation_community_docker_install_1.0.0.sh && \
chmod +x octomation_install.sh && \
./octomation_install.sh
```

## 离线安装（方案二）

访问阿里云盘，下载安装文件，然后以`root`身份执行离线安装脚本`octomation_community_docker_install_offline_<version>.sh`。

> https://www.aliyundrive.com/s/2bnXenxEhAA 提取码: 4o0s

```bash
# 以root身份执行离线安装脚本
chmod +x octomation_community_docker_install_offline_1.0.0.sh
./octomation_community_docker_install_offline_1.0.0.sh

```

安装程序开始进行安装。
# 首次登录OctoMation
## 修改默认密码
安装完成后，使用web浏览器访问https://<OCTOMATION_SERVER_IP> 进行登录，登录页面如下所示：
![image](https://github.com/flagify-com/OctoMation/assets/146854783/9482e1a4-fad8-4e1f-b11d-a155c40ceab4)
默认管理员账号密码：`admin/octomation`
为安全起见，系统会强制要求修改密码，按照提示修改后重新登录即可。

## 导入许可文件
登录成功后显示如下许可页面
![image](https://github.com/flagify-com/OctoMation/assets/146854783/6857f948-287f-4d80-a3d2-f2ef6fd593c3)
点击右上角的导入License，将申请到的产品许可文件导入后，即可开始使用OctoMation。
导入成功后页面将显示各个功能的许可信息：
![image](https://github.com/flagify-com/OctoMation/assets/146854783/01e8f74b-aa15-44f0-a9e0-59abe9d1f73c)

# 安装部署常见问题
## /opt所属的磁盘空间不够
OctoMation默认安装在/opt目录，如果所属磁盘空间不足，执行安装脚本时可加-i参数指定其他安装目录。
例如：

```bash
mkdir /home/octomation
octomation_community_docker_install_1.0.0.sh -i /home/octomation
```

## 安装时未开启防火墙服务，导致安装失败
如安装时未开启防火墙服务，执行安装脚本将出现如下提示：
<img width="976" alt="lQLPJwxghwCUFgTM0M0HoLCKnlo60JVvPgUecQcdZIkA_1952_208" src="https://github.com/flagify-com/OctoMation/assets/146854783/1262384d-f7fb-486e-8361-75541e123348">
执行如下命令开启防火墙后，重新执行安装脚本即可。

```bash
sudo /usr/bin/systemctl start firewalld
```

## shakespeare-executor启动较慢，之后显示安装失败错误信息
安装过程中shakespeare-executor服务启动时间较长，如下图所示
<img width="726" alt="08a0c420c4dda6b3c6125683ad8f2a04" src="https://github.com/flagify-com/OctoMation/assets/146854783/dc17d0cd-5839-4d12-a728-cc34ec9d5011">

接着显示安装失败

<img width="729" alt="b012cb66077c10d48a5ec45f0659cfc4" src="https://github.com/flagify-com/OctoMation/assets/146854783/e20f0233-0975-41a4-b7e9-ea0b2d64e3a6">

该问题与代码加密服务有关系，请重新执行安装脚本。


    


