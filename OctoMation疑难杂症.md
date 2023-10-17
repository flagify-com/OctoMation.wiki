本页面存放各种疑难杂症及处理方法。
# 系统
## 重启操作系统后，各个引擎都多了一个实例，且状态错误。

<img width="1477" alt="image" src="https://github.com/flagify-com/OctoMation/assets/146505187/c809a7b1-011e-44cf-88e1-81b0933af01b">

**问题说明：** 因为OctoMation主要引擎运行在容器中，重启后容器重新获得新的IP地址，导致多出记录。

**解决方法：** 不用处理，1个小时后，系统会自动摘掉该节点。
