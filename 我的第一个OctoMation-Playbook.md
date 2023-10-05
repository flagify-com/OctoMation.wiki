本页将带你完成一个初步的剧本设计。
# 构思逻辑

这个剧本的人逻辑非常简单，只要给Playbook一个输入（IP地址），那么剧本将同时通过两个渠道帮用户查询IP地址的归属地。如果IP归属地属于境外，则发送一条消息到钉钉群组。

![image](https://github.com/flagify-com/OctoMation/assets/146505187/20646490-6890-43f7-87f7-e52efcc96e70)


# 创建剧本草稿
在OctoMation剧本管理页，新建剧本，填写必要的名称和描述，然后通过拖拽方式设计剧本逻辑。本剧本主要涉及到“动作”和“规则”两种节点，按需选择。

<img width="1412" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/24039b50-b85a-4821-871d-1b55eb91f74a">


🐙💡💡💡
> 双击画布中的节点卡片，进入草稿模式，可以填写描述信息

<img width="1120" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/ae76539b-d087-4d52-b1c3-d9b34f7c653c">

按照构思的剧本逻辑，逐项拖拽生成剧本草稿后，点击【保存草稿】按钮。

## 动作编排

在剧本草稿一节，我们重点用到了三个应用动作卡片，分别对应：QQ纯真IP数据库、MaxmindIP数据库和IM工具钉钉。接下来，我们将在剧本编排中逐个使用，将节点从草稿变成真实的应用。

### 设置节点：QQ纯真数据库查IP
继续编辑剧本，点击第一个卡片【QQ纯真数据库查IP】，在弹出的应用列表抽屉的【所用应用】中搜索“QQ”：

<img width="1159" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/6f6d000f-b45f-4941-a45d-8644703af030">

找到应用`IP归属地-QQ纯真IP`，点击图标，在弹出的动作列表中选择：`获取ip归属地信息`，然后在弹出的参数页，为`ip地址`选择一个信息来源字段。

<img width="837" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/47257d36-630a-485c-8bee-2cc75eb7c1ac">

按照剧本逻辑，此处选择【通用字段】中的`sourceAddress`作如入参。

<img width="495" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/9e7e8a5b-ea74-40d3-82d4-7d0dda75a6c7">

选择后，保存卡片信息，进入下一个节点的编排

<img width="1102" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/824cacd0-bd7a-47bb-9ca4-d8d20add318f">

### 设置Maxmind查询IP

操作过程如上，搜索应用【GeoLite2】或【Maxmind】，点选相关动作即可，具体步骤同上，省略。

> 🔔注意动作配置界面，没个动作既有输入参数，也有输出参数。

<img width="845" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/34ee0c5d-9b81-4107-9584-5f84b84392ea">


### 设置钉钉群消息发送

过程如上，在钉钉应用发送消息界面，可以设置消息发送的内容。

> 🔔高级技巧：除了系统帮你选定的变量，你还可以在输入框中填写其它文本与魔术变量占位符一起组合使用。

此处，向钉钉发送消息的内容为：“`发现境外攻击者IP地址：${CEF.src}`”，其中`${CEF.src}`在正式发送之前会被替换成源地址对应的真实IP地址。

<img width="1242" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/0c68d1bf-3a70-4e15-b700-1e3a155cf600">

🚨注意，在这个动作卡片要求必须选择执行资源，也就是调用钉钉发送消息，具体发送到那个群？如果你是首次使用钉钉群消息发送功能，可以通过【新增资源】按钮配置一个钉钉群消息发送参数，主要是Webhook的URL、Token和Secret。


## 使用规则

## 操作审批

# 剧本发布与测试

# 教学视频

