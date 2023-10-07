本文档介绍OctoMation日常使用过程中运维相关知识。
# 容器管理
查看容器镜像：

    docker images

查看当前运行的容器：

    docker ps

进入容器
    
    docker exec -it 容器ID /bin/bash

# 服务启停
## 启停所有服务
    docker-compose -f /opt/shakespeare/docker-compose.yml down
    docker-compose -f /opt/shakespeare/docker-compose.yml up -d
## 启停单个服务
    docker-compose -f /opt/shakespeare/docker-compose.yml  stop 服务名
    docker-compose -f /opt/shakespeare/docker-compose.yml  start 服务名
服务名列表：
* shakespeare-static
* shakespeare-action
* shakespeare-rule-mgmt
* shakespeare-pre
* shakespeare-executor
* shakespeare-mgmt
* shakespeare-zookeeper
* shakespeare-kafka
* shakespeare-es
* shakespeare-mariadb
* shakespeare-java-exe-python

# 系统运行日志如何查看
查看容器日志

    docker logs -f --tail="100" 容器ID

# 健康性检查



# 审计日志查看

# 典型故障与解决方案