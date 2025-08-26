# 2025年夏季《移动软件开发》实验报告



<center>姓名：王桂鑫  学号：23090022041</center>

| 姓名和学号？         | 王桂鑫，23090022041                                          |
| -------------------- | ------------------------------------------------------------ |
| 本实验属于哪门课程？ | 中国海洋大学25夏《移动软件开发》                             |
| 实验名称？           | 实验1：第一个微信小程序                                      |
| 博客地址？           | https://blog.csdn.net/2302_80150991/article/details/150867485 |
| Github仓库地址？     | https://github.com/Gen1ux/Mobile-App-Development.git         |

（备注：将实验报告发布在博客、代码公开至 github 是 **加分项**，不是必须做的）



## **一、实验目标**

1、掌握服务器域名 配置和临时服务器部署；2、掌握 wx.request 接口的用法。



## 二、实验步骤

1.准备：

API密钥申请

进入和风天气API，注册账号，创建项目，并获取API Host和API Key

![image-20250826181928986](C:\Users\HP\Desktop\report_template.assets\image-20250826181928986.png)

![image-20250826181913322](C:\Users\HP\Desktop\report_template.assets\image-20250826181913322.png)

然后对服务器域名进行配置：

在小程序开发者平台配置服务器域名

然后创建项目，使用该AppID创建

先进行页面配置，与lab1一样删除不需要的部分

然后下载天气图标，放到images文件夹目录下

![image-20250826182958924](C:\Users\HP\Desktop\report_template.assets\image-20250826182958924.png)

修改app.json文件代码

<img src="C:\Users\HP\Desktop\report_template.assets\image-20250826183050979.png" alt="image-20250826183050979" style="zoom: 67%;" />



更改页面样式以及排列

可以切换到国内任意的省、市、区

<img src="C:\Users\HP\Desktop\report_template.assets\image-20250826183208815.png" alt="image-20250826183208815" style="zoom: 50%;" />

在JS文件中使用自定义函数getWeather进行实况天气数据的获取。

修改运行逻辑插入获取实况天气数据并填入所需的API Host和API Key

<img src="C:\Users\HP\Desktop\report_template.assets\image-20250826184157863.png" alt="image-20250826184157863" style="zoom: 50%;" />

<img src="C:\Users\HP\Desktop\report_template.assets\image-20250826184218621.png" alt="image-20250826184218621" style="zoom: 67%;" />

生命周期函数onLoad和自定义函数regionChange分别进行调用，表示当页面加载时和切换城市时均主动获取一次实况天气数据。

## 三、程序运行结果

<img src="C:\Users\HP\Desktop\report_template.assets\image-20250826184612554.png" alt="image-20250826184612554" style="zoom:50%;" />

<img src="C:\Users\HP\Desktop\report_template.assets\image-20250826184633789.png" alt="image-20250826184633789" style="zoom: 67%;" />

<img src="C:\Users\HP\Desktop\report_template.assets\image-20250826184655728.png" alt="image-20250826184655728" style="zoom:67%;" />



## 四、问题总结与体会

**API请求检查**：

需要查看Network请求是否发出

要检查返回数据格式是否匹配

总结：

掌握了服务器域名 配置和临时服务器部署；掌握了 wx.request 接口的用法。