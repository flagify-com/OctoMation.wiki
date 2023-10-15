# 安装要求
## 硬件要求
* CPU：4核+
* 指令架构：X86_64
* 内存：8GB+
* 硬盘：200GB+
## 软件要求
* 操作系统：Redhat/Centos 7.x/8.X
* Docker版本：不低于20.10.12
* Docker-compose版本：不低于1.29.2
如系统未安装Docker或Docker-compose，安装脚本将自动在线安装。
建议使用干净、未安装其他软件的系统。

> 💡为保证安装过程顺利，强烈建议CN用户使用国内镜像源进行安装。

## 网络要求
因安装过程需要从互联网yum源服务器获取容器镜像等文件，请确保安装的主机能够访问互联网。
# 安装步骤
## 在线一键安装
下载[OctoMation安装文件](https://github.com/flagify-com/OctoMation/blob/6c0317e38cf5b97daf323d034ccd7057684b3fd0/octomation_community_docker_install_1.0.0.sh)到需要安装的服务器，执行以下命令进行安装：

```bash
# 默认安装
wget https://github.com/flagify-com/OctoMation/install.sh && \
sudo bash install.sh

# 网络加速版
wget https://ghproxy.com/https://github.com/flagify-com/OctoMation/install.sh && \
sudo bash install.sh
```

安装程序开始进行安装。
# 首次登录OctoMation
## 修改默认密码
安装完成后，使用web浏览器访问https://ip 进行登录，登录页面如下所示：
![image](https://github.com/flagify-com/OctoMation/assets/146854783/9482e1a4-fad8-4e1f-b11d-a155c40ceab4)
默认管理员账号密码：admin/octomation
为安全起见，系统会强制要求修改密码，按照提示修改后重新登录即可。
## 导入许可文件
在许可页面，点击右上角的导入License，将申请到的产品许可文件导入后，即可开始使用OctoMation.
![image](https://github.com/flagify-com/OctoMation/assets/146854783/8f7ee919-6e87-44b2-af34-a671103e0293)

# 安装部署常见问题
## /opt所属的磁盘空间不够
OctoMation默认安装在/opt目录，如果所属磁盘空间不足，执行安装脚本时可加-i参数指定其他安装目录。
例如：

    mkdir /home/octomation
    octomation_community_docker_install_1.0.0.sh -i /home/octomation



    


