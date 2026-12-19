---
title: docker 在 linux 上的安装与镜像拉取指南
date: 2026-12-19 12:00:00
author: BatCat
categories:
  - 技术
# 标签，主题文章页会把它列在标题下方
tags:
  - Linux
  - Docker
  - 阿里云 ACR
description: 一篇关于如何在 linux 上快速安装 docker 的备忘录，适用于无法直接安装 docker 或无法直接拉取镜像的机器。
---

![这是头图](https://picgocloud.com/m/y5pp0atb/90366c14-aa04-4a0b-b49b-53e96a4a628e.png "这是头图")

这是一篇关于如何在 linux 上快速安装 docker CE 社区版的备忘录，适用于无法直接安装 docker CE 或无法直接拉取镜像的机器。

## 安装 docker

```bash
# 如果没法直接装 docker ，就先安装 yum-utils 工具包
dnf install -y yum-utils
# 然后添加阿里云 Docker CE 软件源，里面有 docker 的安装包
yum-config-manager --add-repo https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
# 随后便可以安装 docker引擎，docker compose等软件及插件
dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
# 安装完成后把 docker 设为开机自启，并立即开启 docker
systemctl enable docker --now
```

---

## 配置镜像加速器

因为国内环境的问题，现在的镜像加速站不太好找，大部分已经失效了。这是26年8月的加速器站点，可能已经失效。直接编辑Docker 守护进程配置文件：`vim /etc/docker/daemon.json` ，如果没有的话就新建一个，然后加入镜像加速器地址。

```yaml
{
  "registry-mirrors": [
    "https://docker.1ms.run",
    "https://docker.xuanyuan.me"
  ]
}
```

配置完毕后重载 daemon 守护进程并重启 docker 即可。

```bash
# 重载 daemon 守护进程
systemctl daemon-reload
# 重启 docker
systemctl restart docker
# 有正常输出，如 Docker version 29.10.2, build 57d3ebd 就行
docker --version
docker images
```

---

## 镜像拉取与存放

因为拉取镜像或者找镜像真的很麻烦。所以以下提供两种方法：

一种方法是自己打镜像，使用 dockerfile。打完镜像以后存放到自己的 harbor 镜像仓库，或者是阿里云 ACR 镜像仓库。另一种方法是用镜像站，比如 `https://docker.aityp.com/` ，直接获取可拉取的镜像，基本上常见的镜像里面都有。拉取镜像对网站的负担较大，拉取所需的镜像完成了以后及时存到自己的镜像仓库内。

我的阿里云 ACR 镜像仓库中，`batt_solo_object` 中存放个人所需镜像， `batt_class_object` 存放团队所需镜像，按需拉取。具体的话流程是拉取 -> 登录 -> 打 tag -> 推送 -> 按需拉取。拉取与上传速度受带宽因素影响，带宽小的就耐心等一会。

```bash
# 拉取镜像
docker pull [镜像地址]
# 登录 harbor 或 阿里云 ACR, 然后输入密码
docker login --username=[用户名] [阿里云 acr 地址或 harbor 地址]
# 对拉取完成的镜像打 tag
docker tag [镜像id] [镜像名称]:[镜像版本号]
# 推送镜像到 harbor 或 阿里云 ACR
docker push [镜像地址]/[镜像名称]:[镜像版本号]
# 以后按需拉取所需要的镜像，不用找来找去。实在需要更新镜像版本再重新拉一次
docker pull [镜像地址]/[镜像名称]:[镜像版本号]
```

---

## 总结

本文描述了三块内容：安装 docker 、配置镜像加速器和镜像拉取与存放。如果拿到新的服务器忘记了该怎么装docker，可以参考本篇，其安装的就是 Docker 社区版（Docker CE），包含了完整的 Docker 引擎及核心配件。
