这个页面的内容：OctoMation接收一条外部事件，识别出是特定事件类型后，自动触发对应的事件处置剧本。

# 外部事件接入OctoMation
首先，我们假设有一条用户登录失败的安全事件，文本内容是：

```
192.168.2.250:Failed password for user root from 173.249.50.120 port 38142 ssh2
```
现在该事件被SIEM厂商直接发送到了Kafka消息队列，OctoMation即将消费到事件消息进行处置。

假定，Kafka消息队列的连接信息如下：

- Bootstrap地址：192.168.2.251:9092
- 消息队列名称：BRUTE_FORCE_TOPIC



登录OctoMation后台，进入【事件管理】｜【事件接入】菜单，新建接入规则。

![](/images/hg-incident-pre-01.png)

填写相关字段，包括：

- 配置名：Pre_Brute_Force
- 描述：暴力破解事件接入规则
- 消息队列：BRUTE_FORCE_TOPIC
- 服务器：192.168.2.251:9092
- 解析类型：Grok
    - 正则名：Regex_Brute_Force
    - 正则：`%{IP:dst_ip}:Failed password for user %{USERNAME:dst_user} from %{IP:src_ip} port %{NUMBER:src_port} ssh2`
    - 日志样例：`192.168.2.250:Failed password for user root from 173.249.50.120 port 38142 ssh2`
- 或解析类型：JSON
    - 日志样例：`{"dst_user":"root","src_ip":"173.249.50.120","src_port":"38142","dst_ip":"192.168.2.250","msg":"192.168.2.250:Failed password for user root from 173.249.50.120 port 38142 ssh2"}`
- 或解析类型：CEF
    - 日志样例：`cef:`
 


点击【下一步】。如果正则和日志样本匹配正常，进入字段映射界面。此处，安全人员需要将原始事件里的关键信息，映射到通用日志格式CEF对应的字段，如：


- 消息：msg
- 源地址：src
- 源端口：spt
- 目的地址：dst
- 目的用户：duser

完成映射后，点击【下一步】。



进入规则设置页面，此处针对已经格式化后的安全事件信息字段进行一定的判断，以设置该事件对应的事件类型。



点击【新增】创建规则，通过勾选方式，设置规则内容，此处规则逻辑如下：

如果格式化后的事件信息字段msg中包含“Failed password”这个字符串，那么设置【执行结果】的【风险等级】为“1”（**该字段必须设置，且必须大于0**），设置【执行结果】的【事件类型名称】为“暴力破解”。



点击【校验】通过后，保存该规则，完成规则创建。

# OctoMation收到事件后触发剧本

首先，你需要有一个现成的剧本，请参考[[我的第一个OctoMation Playbook]]，其次，你需要预先定义一个事件类型，如：“暴力破解”，并将其鱼剧本“暴力破解处置剧本”进行绑定。

# 触发事件，查看效果

通过syslog模拟发送事件，登录OctoMation后台查看事件和剧本执行情况。