在编排剧本时，偶尔会用到一些比较复杂的规则，比如（只举例格式不讨论逻辑）:
```ip地址不为空  并且 （ip地址不等于127.0.0.1或者ip地址不等于192.168.1.1）```，那么该如何创建这样的规则呢？
## 步骤一：切换规则节点到专家模式，点击新增规则
![image](https://github.com/flagify-com/OctoMation/assets/148321736/c8109d5d-9649-42b5-a132-ba2f64764b8a)

## 步骤二：新建规则
### 新建第一个规则：ip地址不为空
![image](https://github.com/flagify-com/OctoMation/assets/148321736/437eb322-fcca-467a-9acc-607c19c38114)
### 新建第二个规则：ip地址不等于127.0.0.1
![image](https://github.com/flagify-com/OctoMation/assets/148321736/5c90a643-89bd-4414-892a-0560646335e1)
![image](https://github.com/flagify-com/OctoMation/assets/148321736/b568179e-e29e-4218-80fe-1a67a0ffcbf3)
### 新建一条空的规则，然后点击前面的操作符添加括号
![image](https://github.com/flagify-com/OctoMation/assets/148321736/aa7d70a9-cedf-4908-bf37-99ab5e0c9bb0)
![image](https://github.com/flagify-com/OctoMation/assets/148321736/79f6ceb8-3e54-4610-b81c-4c6c3d045394)
![image](https://github.com/flagify-com/OctoMation/assets/148321736/8f3df1ba-898f-4a22-a932-a566f693f970)
### 点击最后的括号，添加第三条规则：ip地址不等于192.168.1.1
![image](https://github.com/flagify-com/OctoMation/assets/148321736/5f390cdb-2a54-456f-91b6-b32aa3fe850d)
![image](https://github.com/flagify-com/OctoMation/assets/148321736/62b781b9-3eb4-45d7-92bf-6433ac2d9dfd)
### 点击空规则前的操作符，删除空规则
![image](https://github.com/flagify-com/OctoMation/assets/148321736/7911ca13-01c3-4c6e-90e8-a8743ef49e66)
![image](https://github.com/flagify-com/OctoMation/assets/148321736/8941bf7a-da6a-49ff-af4f-f9c2bdd2a33f)
## 步骤三：设置规则执行结果并点击校验
![image](https://github.com/flagify-com/OctoMation/assets/148321736/7eb4abaa-fb9a-4597-956c-5b59a28ce2e5)

