除了Kafka和Syslog之外，系统提供了api用来接收小规模的事件（需要使用Octomation 1.1.0以上版本）。  

[API接口说明](https://github.com/flagify-com/OctoMation/wiki/Octomation%E7%B3%BB%E7%BB%9F%E5%8A%9F%E8%83%BD%E5%AF%B9%E6%8E%A5%E6%8E%A5%E5%8F%A3#31%E4%BA%8B%E4%BB%B6api%E6%8E%A5%E5%85%A5)

## 1.创建事件接入
![image](https://github.com/flagify-com/OctoMation/assets/148321736/25069746-b4f1-4eba-9ea4-517f581f8c04)
## 2.选择API接入方式  
![image](https://github.com/flagify-com/OctoMation/assets/148321736/7ad0d26f-bb57-4728-bc17-2ffbbac840b7)
## 3.完成日志解析并保存事件接入
## 4.创建一个事件接入token
![image](https://github.com/flagify-com/OctoMation/assets/148321736/9bdb680f-4b59-47ee-973b-04819d1ca26b)

## 5.调用系统API验证
系统api接口文档:[事件接入API](https://github.com/flagify-com/OctoMation/wiki/Octomation%E7%B3%BB%E7%BB%9F%E5%8A%9F%E8%83%BD%E5%AF%B9%E6%8E%A5%E6%8E%A5%E5%8F%A3#31%E4%BA%8B%E4%BB%B6api%E6%8E%A5%E5%85%A5)
示例：
```curl
curl --location --request POST 'https://ip：port/odp/api/pre/event'  -k -i \
--header 'Content-Type: application/json' \
--header 'token: 步骤4创建的token' \
-d '{
    "preApiName":"步骤1创建的事件接入配置名",
    "log":"日志内容"
}'
```
## 6.验证是否生成事件