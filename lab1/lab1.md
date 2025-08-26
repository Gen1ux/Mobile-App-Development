# 2025年夏季《移动软件开发》实验报告



<center>姓名：王桂鑫  学号：23090022041</center>

| 姓名和学号？         | 王桂鑫，23090022041                                          |
| -------------------- | ------------------------------------------------------------ |
| 本实验属于哪门课程？ | 中国海洋大学25夏《移动软件开发》                             |
| 实验名称？           | 实验1：第一个微信小程序                                      |
| 博客地址？           | https://blog.csdn.net/2302_80150991/article/details/150773657 |
| Github仓库地址？     | https://github.com/Gen1ux/Mobile-App-Development.git         |

（备注：将实验报告发布在博客、代码公开至 github 是 **加分项**，不是必须做的）



## **一、实验目标**

1、学习使用快速启动模板创建小程序的方法；2、学习不使用模板手动创建小程序的方法。



## 二、实验步骤

1.自动生成小程序

打开微信开发者工具，新建项目，填入相关信息，小程序ID使用测试号创建

创建成功后进行编译即可运行

<img src="C:\Users\HP\Desktop\移动软件开发\lab1\lab1.assets\image-20250825143529359.png" alt="image-20250825143529359" style="zoom:33%;" />

2.手动创建小程序

1.**项目初始化**

选择空白文件夹myDemo创建新项目

删除不必要的文件和代码：

删除utils文件夹

删除pages/logs目录

清空index.wxml、index.wxss、app.wxss文件内容

简化index.js和app.js文件

<img src="C:\Users\HP\Desktop\移动软件开发\lab1\lab1.assets\image-20250825163432094.png" alt="image-20250825163432094"  />

2.**页面配置**

修改app.json文件，删除不必要的页面路径



3.**视图设计**

创建页面结构，包含：

`<image>`组件显示头像

`<text>`组件显示昵称

`<button>`组件触发获取信息

添加本地图片资源到images文件夹

![image-20250825163510434](C:\Users\HP\Desktop\移动软件开发\lab1\lab1.assets\image-20250825163510434.png)

4.**逻辑实现**

在WXML中设置按钮获取用户信息：

<img src="C:\Users\HP\Desktop\移动软件开发\lab1\lab1.assets\image-20250825163547229.png" alt="image-20250825163547229" style="zoom: 67%;" />



## 三、程序运行结果

**1.自动生成小程序：**

创建成功后即可跳转至第一个界面，点击空白头像唤起选择微信头像，成功运行

<img src="C:\Users\HP\Desktop\移动软件开发\lab1\lab1.assets\image-20250825143529359.png" alt="image-20250825143529359" style="zoom:33%;" />

<img src="C:\Users\HP\Desktop\移动软件开发\lab1\lab1.assets\image-20250825143554916.png" alt="image-20250825143554916" style="zoom:33%;" />

<img src="C:\Users\HP\Desktop\移动软件开发\lab1\lab1.assets\image-20250825143629609.png" alt="image-20250825143629609" style="zoom:33%;" />

2.手动创建小程序

自动加载本地图片（未获取时）

<img src="C:\Users\HP\Desktop\移动软件开发\lab1\lab1.assets\image-20250825161444129.png" alt="image-20250825161444129" style="zoom:33%;" />

点击获取后加载微信头像和昵称

<img src="C:\Users\HP\Desktop\移动软件开发\lab1\lab1.assets\image-20250825163810564.png" alt="image-20250825163810564" style="zoom:33%;" />



## 四、问题总结与体会

**问题**：由于版本原因，无法一次性获取微信头像和昵称，需要分别授权，故得到默认头像和昵称

**总结与体会**：通过对这个简单小程序的开发，加深了对小程序页面，逻辑和视图以及相关代码的理解

