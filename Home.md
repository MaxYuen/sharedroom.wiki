Welcome to the sharedroom wiki!
> 提示：文章写完后，目录可以自动生成，如何生成可参考右边的帮助文档

@[[TOC](https://github.com/MaxYuen/sharedroom/wiki/%E6%96%87%E7%AB%A0%E7%9B%AE%E5%BD%95)](文章目录)

该系统适合于希望在共享空间（如共享自习室、共享棋牌室、共享台球室）创业的人群，包括：

  1. 它支持单个门店的管理 
  2. 它支持多个门店的管理 
  3. 它支持连锁、加盟门店管理
  4. 它支持面向多商户（单个/多个门店）提供共享空间管理服务的SaaS软件服务提供商提供能力

所有系统代码均可直接部署运行（硬件设备的互联在涂鸦 IOT 平台）。当然，这些系统的运行需要您有一定的开发能力或者有对应开发资源可供使用，**具备一定的技术门槛**。如感兴趣，请与我联系(hoolming.yuen@gmail.com)～

# 一、功能概述

![在这里插入图片描述](https://img-blog.csdnimg.cn/d265a47f181a4455b1178d15d81e2dda.png)



# 二、功能截图

## 1、小程序

![在这里插入图片描述](https://img-blog.csdnimg.cn/52f4d8730bef4c9ea9cfab154f4b96ca.png)
![在这里插入图片描述](https://img-blog.csdnimg.cn/7362ecddd95f42f1be67738f3da39e38.png)
![在这里插入图片描述](https://img-blog.csdnimg.cn/4c2b6c11c85b4839a0da086ca1cbdc30.png)

## 2、后台管理系统

![在这里插入图片描述](https://img-blog.csdnimg.cn/58959727d8e9494fad24b899e6139af7.png)

## 3、支持的硬件

原则上，所有支持 zigbee 协议的硬件均可接入该系统，但需要极少的定制开发，当前系统已实现门禁控制、灯具开关控制等功能，设备优先推荐涂鸦设备，管理功能相对简单、统一。
![在这里插入图片描述](https://img-blog.csdnimg.cn/130868bfad744eccb6af5858908fb099.png)




# 三、代码截图

资产清单
![在这里插入图片描述](https://img-blog.csdnimg.cn/000ec77d16af4ba39edd068317fd0681.png)


## 1、后端服务系统

后端服务系统面向后台管理系统、小程序提供服务，基于 java 语言开发，使用 spring 核心、spring boot 进行开发，工程基于 maven 进行依赖管理，且已实现前后端分离。工程结构可参见下图：
![在这里插入图片描述](https://img-blog.csdnimg.cn/45bea9d126ad49daad13d094ce72a284.png)



## 2、小程序

小程序面向 C 端用户提供可视化能力接入，工程结构可参见下图：
![在这里插入图片描述](https://img-blog.csdnimg.cn/f8b05657627646009da7000b3e442b9d.png)


## 3、后台管理系统

支持多租户登录、超级管理员登录，基于 Vue 2.0 开发，工程结构可参见下图：
![在这里插入图片描述](https://img-blog.csdnimg.cn/289ca457f8514c2480fce94364f8f955.png)


## 4、数据库

![在这里插入图片描述](https://img-blog.csdnimg.cn/277c9de523194d659c40dcd82edad64f.png)

![在这里插入图片描述](https://img-blog.csdnimg.cn/675073bac6054532b4844c9045f87a98.png)