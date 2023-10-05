完整地介绍一个应用开发的整个过程，并提供参考视频。

# 应用APP开发思路

在你正式编写一款OctoMation应用APP之前，请你想好以下几个问题：
- 我的应用对接的是何种产品？
- 应用具备哪些动作？
- 应用动作有没有查询、写入和通知的特征？
- 应用是否需要API KEY、密码等信息？
- 应用输出的格式是什么？
- 下游产品会用到本应用的哪些输出结果？
- 应用会不会出错，如何告诉系统？
- ……

接下来，我们以编写一款IPinfo.io的IP地址地理信息（Geolocation）查询应用为例，介绍如何快速完成你的第一个OctoMation应用APP开发。
> IPinfo——值得信赖的 IP 地址数据源。
> IPinfo 于 2013 年由前 Facebook 工程师本-道林（Ben Dowling）创立，它以成为目前最可靠、最准确、最深入的 IP 地址数据源而自豪。IPinfo处理数 TB 的数据，生成定制的 IP 地理定位、公司、运营商和 IP 类型数据集。

我们将编写一款应用APP，支持在OctoMation中编排该应用以实现查询IP地理信息，预期的效果是这样的：

<img width="1167" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/16fe5a43-e792-49ad-8fd2-a22ec6e2b8a2">


# 应用开发辅助工具

让我们正式开始吧！假设OctoMation的地址是`https://192.168.0.1/`，在你成功登录后使用浏览器访问：`https://192.168.0.1/dev`即可直接进入图形化应用开发工具的界面。

## 填写应用基本信息

首先需要我们填写该应用有关的基本信息、应用版本、主文件（此处自定义为：`ipinfo.py`）和Logo图片等。

<img width="1451" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/135821ed-50ef-4361-a439-f5c3fe02102e">


## 设置应用资源配置参数

要使用IPinfo网站查询的API必须提供一个身份认证的Token，所以我们在资源配置处增加一个token字段。
<img width="1047" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/fbf3cacf-6bd4-4edd-a581-f2609813f7cb">

请注意，该字段属于敏感信息，我们选择其类型为`password`，且`必须填写`。

<img width="842" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/6b53388b-481a-438e-a02f-108b4a679390">


## 设置应用动作及初入参

## 渲染应用输出结果

## 编写应用APP文档

## 在线测试应用开发结果

## 编写单元测试（增强）

# 打包上传应用APP

# 作战室测试应用APP