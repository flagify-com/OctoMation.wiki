这个页面的内容：OctoMation接收一条外部事件，识别出是特定事件类型后，自动触发对应的事件处置剧本。

![image](https://github.com/flagify-com/OctoMation/assets/146505187/745f96f5-7e54-478b-a48c-5120377835b3)


# 1. 通过Kafka接收外部事件
首先，我们假设一条来自上游SIEM产品的安全告警事件，文本内容是：

```
192.168.2.250 is under attack of brute force to user root from 173.249.50.120 port 38142 ssh2
```

现在该事件被SIEM产品通过Kafka发送到了OctoMation，OctoMation即将消费到事件消息进行处置。

假定，Kafka消息队列的连接信息如下：

- Bootstrap地址：192.168.2.251:9092
- 消息队列名称：BRUTE_FORCE_TOPIC


登录OctoMation后台，进入【事件管理】｜【事件接入】菜单，新建接入规则。填写相关字段，包括：

- 配置名：Pre_Brute_Force
- 描述：暴力破解事件接入规则
- 消息队列：SIEM_ALERT
- 服务器：192.168.2.251:9092

<img width="1447" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/a4798f4f-eaac-441e-8921-f215ac357452">


- 解析类型：Grok
    - 正则名：Regex_Brute_Force
    - 正则：`%{IP:dst_ip} is under attack of %{DATA:attack_type} to user %{USERNAME:dst_user} from %{IP:src_ip} port %{NUMBER:src_port} ssh2`
    - 日志样例：`192.168.2.250 is under attack of brute force to user root from 173.249.50.120 port 38142 ssh2`

<img width="833" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/783b8ce9-d8e1-499b-8ebf-7b89c96e8aab">


点击【下一步】。如果正则和日志样本匹配正常，进入字段映射界面。此处，安全人员需要将原始事件里的关键信息，映射到通用日志格式CEF对应的字段，如：

<img width="847" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/30d38a02-30dc-45cb-81f8-f38549b505e5">

- 消息：msg
- 源地址：src
- 源端口：spt
- 目的地址：dst
- 目的用户：duser
- 类型：type

完成映射后，点击【下一步】。



进入规则设置页面，此处针对已经格式化后的安全事件信息字段进行一定的判断，以设置该事件对应的事件类型。



点击【新增】创建规则，通过勾选方式，设置规则内容，此处规则逻辑如下：

如果格式化后的事件信息字段msg中包含“brute force”这个字符串，那么设置【执行结果】的【风险等级】为“1”（**该字段必须设置，且必须大于0**），设置【执行结果】的【事件类型名称】为“暴力破解”。



点击【校验】通过后，保存该规则，完成规则创建。

# 2. 收到事件后触发剧本

首先，你需要有一个现成的剧本，请参考[[我的第一个OctoMation Playbook]]，其次，你需要预先定义一个事件类型，如：“暴力破解”，并将其鱼剧本“暴力破解处置剧本”进行绑定。

# 3. 模拟一个事件看效果

通过syslog模拟发送事件，登录OctoMation后台查看事件和剧本执行情况。让我们重新梳理一下整个接入过程：

1. 我们编排了一个处置暴力破解事件安全剧本【暴力破解处置剧本】
2. 我们创建了一个【暴力破解】事件类型，并设置默认执行【暴力破解处置剧本】
3. 我们做了事件接入规则【暴力破解事件接入规则】，如果事件格式满足指定条件，就将其事件类型设置为【暴力破解】

这样，当接入配置中的Kafka消息队列中收到一条暴力破解的安全事件，那么系统将自动创建一个类型为【暴力破解】的事件，同时自动触发安全剧本【暴力破解处置剧本】进行自动化应急响应。

**测试发送一条数据**

这里，通过Kafka Client做一个测试，以SIEM身份向消息队列里发送一条测试的事件。

```
192.168.2.250 is under attack of brute force to user root from 173.249.50.120 port 38142 ssh2
```


**OctoMation收到消息并创建了安全事件**

事件发送后将被OctoMation消费，根据我们定义的事件接入规则【暴力破解事件接入规则】，系统自动创建了【暴力破解】类型的安全事件，并自动执行了其绑定的安全剧本。

# 4. 视频演示

我们将在Bilibili网站上传操作视频，请稍后。