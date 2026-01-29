一、上传新的证书文件

1、在服务器上创建存放新证书的目录

mkdir -p /opt/shakespeare/soft/nginx-config/honeyguide-conf

2、把证书文件certificate.crt和private.key上传到该目录

二、修改docker-compose.yml文件

1、备份docker-compose.yml文件

cp /opt/shakespeare/docker-compose.yml /opt/shakespeare/docker-compose.yml.backup

2、修改shakespeare.static容器的目录映射

vi /opt/shakespeare/docker-compose.yml

找到容器目录的映射配置：

Image
将注释#和空格去掉，注意缩进，改为如下：

Image
三、删除和重启shakespeare-static容器

1、停止容器
docker-compose -f /opt/shakespeare/docker-compose.yml stop shakespeare-static

2、删除容器

docker ps -a | grep shakespeare-static
docker rm -f xxxxxxxxxxxx(上一个命令获得的12位的容器ID)

3、启动容器

docker-compose -f /opt/shakespeare/docker-compose.yml start shakespeare-static