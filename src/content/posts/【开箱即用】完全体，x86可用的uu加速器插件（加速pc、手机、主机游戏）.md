---
title: 【开箱即用】完全体，x86可用的UU加速器插件（加速PC、手机、主机游戏）
published: 2026-12-18
description: 初步实现PC、手机游戏加速功能解锁
image: https://pximg.yumehinata.com/img-master/img/2026/12/09/00/00/34/153006622_p0_master1200.jpg
tags:
  - UU
  - UUgamebooster
  - NX30pro
category: 笔记
draft: true
---

封面图：[https://www.pixiv.net/artworks/153006622](https://www.pixiv.net/artworks/153006622)

## 声明：

依旧 AI 编程，依旧 vibe coding，所以你其实知道幻梦想说什么的。

“本项目在开发过程中使用了 **AI Agent** ，代码与文档可能存在错误或未覆盖的场景。请在部署前自行审阅并测试，谨慎用于重要环境。”

另外，**这个项目仅为学习使用，请勿进行盈利，请尊重网易对软件的知识产权。**

## 前言：

之前一篇文章说大概是全文第一，现在可以说大概是全文第二。不过，这次带来了全新升级。不需要 Qemu ，不需要 Docker，因此对系统环境要求更简单了（大概是 openwrt 就行，但是测试是在 24.10 上进行的，不建议低于此版本）

::github{repo="YumeHinata/luci-app-uugamebooster-x86"}

## 安装与使用：

首先进入仓库的 Release 页 [YumeHinata/luci-app-uugamebooster-x86/releases](https://github.com/YumeHinata/luci-app-uugamebooster-x86/releases) 下载最新的安装包或者源码

下载完成后进入到 openwrt 后台，

![](./images/%E3%80%90%E5%BC%80%E7%AE%B1%E5%8D%B3%E7%94%A8%E3%80%91%E5%AE%8C%E5%85%A8%E4%BD%93%EF%BC%8Cx86%E5%8F%AF%E7%94%A8%E7%9A%84uu%E5%8A%A0%E9%80%9F%E5%99%A8%E6%8F%92%E4%BB%B6%EF%BC%88%E5%8A%A0%E9%80%9Fpc%E3%80%81%E6%89%8B%E6%9C%BA%E3%80%81%E4%B8%BB%E6%9C%BA%E6%B8%B8%E6%88%8F%EF%BC%89/QQ_2026-12-18_15-42-45.png)

“点击”系统-软件包-上传软件包，

![](./images/%E3%80%90%E5%BC%80%E7%AE%B1%E5%8D%B3%E7%94%A8%E3%80%91%E5%AE%8C%E5%85%A8%E4%BD%93%EF%BC%8Cx86%E5%8F%AF%E7%94%A8%E7%9A%84uu%E5%8A%A0%E9%80%9F%E5%99%A8%E6%8F%92%E4%BB%B6%EF%BC%88%E5%8A%A0%E9%80%9Fpc%E3%80%81%E6%89%8B%E6%9C%BA%E3%80%81%E4%B8%BB%E6%9C%BA%E6%B8%B8%E6%88%8F%EF%BC%89/QQ_2026-12-18_15-44-48.png)

选择刚刚下载的 ipk 文件，上传即可。

安装完成后来到加速器插件的页面

![](./images/%E3%80%90%E5%BC%80%E7%AE%B1%E5%8D%B3%E7%94%A8%E3%80%91%E5%AE%8C%E5%85%A8%E4%BD%93%EF%BC%8Cx86%E5%8F%AF%E7%94%A8%E7%9A%84uu%E5%8A%A0%E9%80%9F%E5%99%A8%E6%8F%92%E4%BB%B6%EF%BC%88%E5%8A%A0%E9%80%9Fpc%E3%80%81%E6%89%8B%E6%9C%BA%E3%80%81%E4%B8%BB%E6%9C%BA%E6%B8%B8%E6%88%8F%EF%BC%89/QQ_2026-12-18_20-52-37.png)

当点击检查官方更新后，第一次使用会提示下载并自动补丁更新。

![](./images/%E3%80%90%E5%BC%80%E7%AE%B1%E5%8D%B3%E7%94%A8%E3%80%91%E5%AE%8C%E5%85%A8%E4%BD%93%EF%BC%8Cx86%E5%8F%AF%E7%94%A8%E7%9A%84uu%E5%8A%A0%E9%80%9F%E5%99%A8%E6%8F%92%E4%BB%B6%EF%BC%88%E5%8A%A0%E9%80%9Fpc%E3%80%81%E6%89%8B%E6%9C%BA%E3%80%81%E4%B8%BB%E6%9C%BA%E6%B8%B8%E6%88%8F%EF%BC%89/QQ_2026-12-18_21-24-59.png)

之后勾选启用，保存并应用即可完成启动。

## 从零开始编译：
