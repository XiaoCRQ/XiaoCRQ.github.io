---
title: ArchLinux 的基本配置
published: 2026-12-04
description: 怎么配置 ArchLinux 系统
image: ''
tags: ["Linux", "ArchLinux", "系统配置"]
category: 指南
draft: false
lang: ''
---

# 准备工作

- 连接互联网

> 无线网卡

  ```bash
   nmcli device wifi connect <网络名> --ask
   输入密码回车
  ```

- 开启代理

  - 路由转发

    - 使用移动设备开启热点并连接电脑
    > 无无线网卡可用USB共享网络替代

    - 移动设备打开代理软件
       1. 设置代理端口 http / https
       2. 打开来自局域网的连接

    - 查询路由地址

      ```bash
      ip route show
      显示类似于如下内容 其中 default via 后面的为路由地址
      default via 192.168.2.1 dev wlo1 proto dhcp src 192.168.2.13 metric 600 
      default via 192.168.2.1 dev wlo1 proto dhcp src 192.168.2.13 metric 3003 
      192.168.2.0/24 dev wlo1 proto kernel scope link src 192.168.2.13 metric 600 
      192.168.2.0/24 dev wlo1 proto dhcp scope link src 192.168.2.13 metric 3003 
      ```

    - 设置终端代理

      ```bash
      export http_proxy=http://路由地址:转发端口
      export https_proxy=http://路由地址:转发端口
      ```

    - 检测链接

      ```bash
      ping bing.com
      ping youtube.com
      ```

- 安装重点软件

  - [yay](https://github.com/Jguer/yay)

  ```bash
  git clone https://aur.archlinux.org/yay.git
  cd yay
  makepkg -si
  ```

  - [paru](https://github.com/Morganamilo/paru)

  ```bash
  git clone https://aur.archlinux.org/paru.git
  cd paru
  makepkg -si
  ```

  - [Clash-Verge-Rev](https://www.clashverge.dev/)

  ```bash
  paru -S clash-verge-rev-bin
  ```

# 配置桌面

- [Hyprland](https://hypr.land/) 安装

> 此处使用 [End-4](https://github.com/end-4/dots-hyprland) 的 `Hyprland` 配置作为默认配置

- 使用安装脚本 [来自End-4](https://github.com/end-4/dots-hyprland)

    ```bash
    bash <(curl -s https://ii.clsty.link/get)
    ```

- 重启

# 配置软件

- 安装输入法

  - 安装

  ```bash
   sudo pacman -S fcitx5 fcitx5-chinese-addons fcitx5-configtool
  ```

  - 配置输入法

  ```bash
   fcitx5-configtool
  ```

- 安装常用软件

  ```bash
  sudo pacman -S 软件
  ```

  - QQ —— `linuxqq`
  - Office —— `libreoffice-fresh libreoffice-fresh-zh-cn`
  - 终端文件管理器 —— `yazi`
  - 资源监视器 —— `btop`
  - 文件查找 —— `fzf`
  - ls升级 —— `lsd`
  - 显示器配置 —— `nwg-displays`
  - Neovide(nvim的gui渲染程序) —— `neovide`
  - 浏览器 —— `zen-browser`

# 配置登录界面

## sddm

  ```bash
  sudo pacman -S sddm
  sudo systemctl enable sddm
  ```

## 无sddm (无缝启动)

### 设置TTY1自动登录

- 创建overrride

```bash
sudo nvim /etc/systemd/system/getty@tty1.service.d/override.conf
```

- 写入

```bash
[Service]
ExecStart=
ExecStart=-/usr/bin/agetty --autologin <你的用户名> --noclear %I $TERM
```

- 重载systemd

```bash
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
```

- 测试(可选)

> 自动登录为成功

```bash
sudo systemctl restart getty@tty1
```

### fish自动启动桌面

- 编辑config.fish

```bash
nvim ~/.config/fish/config.fish
```

- 写入

```bash
if test -z "$WAYLAND_DISPLAY"; and test (tty) = "/dev/tty1"
    exec start-hyprland
end
```

### Hyprland启动若显示需要输入用户密钥

#### 设置keyring为空(安全性略低)

安装seahorse,设置login的密钥为空即可

#### 开机显示锁屏解锁界面(已废弃)

在Hyprland的exec文件下写入

```bash
exec-once = sleep 1 && loginctl lock-session
```
