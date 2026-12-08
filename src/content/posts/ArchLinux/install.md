---
title: ArchLinux 的双系统安装
published: 2026-12-04
description: 怎么安装 ArchLinux 双系统
image: ''
tags: ["Linux", "ArchLinux", "系统安装"]
category: 指南
draft: false
lang: ''
---

# 准备工作

- **Arch Linux** 官方文档[此处](https://wiki.ArchLinuxcn.org/wiki/%E5%AE%89%E8%A3%85%E6%8C%87%E5%8D%97)
- 下载 **Arch Linux** 的镜像

  > [清华源](https://mirrors.tuna.tsinghua.edu.cn/ArchLinux/iso/2024.10.01/)下载
  >
  > [阿里云](https://mirrors.aliyun.com/ArchLinux/iso/2024.10.01/)下载

- 物理机准备启动U盘

  > [rufus](https://rufus.ie/zh/)单镜像刻录
  >
  > [ventoy](https://www.ventoy.net/en/index.html)多镜像刻录

- 虚拟机安装准备

  - 正常创建虚拟机
  - 修改引导为UEFI
    > 虚拟机设置 -> 选项 -> 高级 -> UEFI -> 确定
  - 启动后检测是否为UEFI启动
    > ls /sys/firmware/efi/efivars
    > 报错/文件不存在/文件为空 则不是UEFI启动

- 启动 `虚拟机` / `刻录好的U盘`

# 开始安装

## 硬盘分区

- 查看分区和硬盘

```bash
 fdisk -l 
```

- 创建分区

> 根据自己需求分区
> 划分 `swap` 分区以及 `linuxfile` 分区

```bash
  cfdisk /dev/<你的硬盘>
```

- 格式化分区

  > 如果你为Arch准备了单独的EFI分区 (双系统无需处理)
  > mkfs.fat -F 32 /dev/efi_system_partition

  - 格式化交换分区

  ```bash
   mkswap /dev/<交换分区>
  ```

  - 格式化btrfs文件系统

  ```bash
   mkfs.btrfs /dev/<文件分区> -f
  ```

- 挂载分区

  - 挂载root

  ```bash
   mount /dev/<root分区> /mnt
   btrfs subvolume create /mnt/@
   umount /mnt
   mount -o noatime,compress=zstd,subvol=@ /dev/<root分区> /mnt
  ```

  - 挂载home
  > 若事先准备了 `home` 分区

  ```bash
  mkdir /mnt/home
  mount -o noatime,compress=zstd /dev/<home分区> /mnt/home
  ```

  - 挂载efi和swap分区

  ```bash
  mount /dev/<EFI分区> /mnt/boot/efi --mkdir
  swapon /dev/<swap分区>
  ```

## 连接网络

- 使用 **网线/虚拟机(NAT模式)** 未自动连接下使用

```bash
 ip link
```

- 使用 **无线网卡**

```bash
 iwctl // 进入网络管理
 station list // 列出网卡列表 [一般 wlan0 为主机无线网卡]
 station <网卡名> connect <wifi> // 连接网络
 quit // 连接成功后退出
```

- 测试 **连接**

```bash
 ping bing.com
```

- 设置时区

```bash
 timedatectl set-timezone Asia/Shanghai
```

## 安装系统

- 选择镜像站

```
 vim /etc/pacman.d/mirrorlist
 添加如下镜像源
 Server = https://mirrors.ustc.edu.cn/ArchLinux/$repo/os/$Arch
 Server = https://mirrors.tuna.tsinghua.edu.cn/ArchLinux/$repo/os/$Arch
```

> 也可以通过以下指令下载中国境内的镜像源，再通过 **vim /etc/pacman.d/mirrorlist** 将需要的镜像源取消注释
> 缺点是原来的镜像源会被覆盖

```bash
 curl -L 'https://ArchLinux.org/mirrorlist/?country=CN&protocol=https' -o /etc/pacman.d/mirrorlist
```

- 更新包管理器

```bash
 pacman -Syu
```

- 安装基础软件包

> 其中的 `linux-zen` 为系统内核，如果追求稳定可以选择 `linux` 版本

```bash
  pacstrap -K /mnt base base-devel linux-zen linux-zen-headers linux-firmware intel-ucode btrfs-progs efibootmgr grub
```

- 推荐安装的软件

  - 开发与编辑：git、neovim
  - 网络管理：networkmanager、dhcpcd
  - 系统工具：openssl（加密库）、os-prober（用于 GRUB 检测其他系统）
  - 硬件与文件系统支持：ntfs-3g（读写 NTFS 分区）、bluez 与 bluez-utils（蓝牙支持）
  - Shell：fish

```bash
  pacstrap -K /mnt git neovim networkmanager dhcpd openssl os-prober ntfs-3g bluez bluez-utils fish
```

## 基础配置
>
> 使用 **nvim** 配置文件时
> 可以使用 </> 键来查找要修改的代码
> 可以使用 <n/N> 键来在搜索结果之间跳转

- 挂载配置

```bash
 genfstab -U /mnt >> /mnt/etc/fstab
 arch-chroot /mnt
```

- 时间配置

```bash
 ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
 hwclock --systohc
```

- 语言配置

```bash
 nvim /etc/locale.gen
 取消en_US.UTF-8和zh_CN.UTF-8前的注释
 locale-gen
 nvim /etc/locale.conf
 第一行写入LANG=en_US.UTF-8
 安装了中文字体之后可以改成zh_CN.UTF-8
 注意: zh_CN.UTF-8在非桌面环境下会导致乱码
```

- 网络配置

```bash
 nvim /etc/hostname
 第一行写入你的<主机名称>
 systemctl enable dhcpcd
 systemctl enable NetworkManager
```

- Initramfs配置

```bash
 nvim /etc/mkinitcpio.conf
 在HOOKS的括号中添加btrfs
 mkinitcpio -P
```

- Pacman配置

```bash
 检查/etc/pacman.d/mirrorlist
 nvim /etc/pacman.conf
 取消Color和ParallelDownloads前的注释
 加上一行 ILoveCandy  吃豆人彩蛋
 pacman -Syu
```

- 用户配置

  - 设置root密码

  ```bash
   passwd
   <输入密码然后回车> [密码的输入是不会显示]
  ```

  - 添加用户

  ```bash
   useradd -m -G wheel <用户名>
   passwd <用户名>
  ```

  - 为 `wheel` 组中的用户添加sudo权限 - 类似于windows下的管理员权限

  ```bash
   nvim /etc/sudoers
   将 <Uncomment to allow members of group wheel to execute any command>** 下面一行的注释去除
   使用 :w! 强制写入
  ```

  - 设置用户shell

  ```bash
   su <用户名>
   查找shell的位置
   whereis fish

   chsh -s <fish的路径 - 第一段路径>
   chsh -s /usr/bin/fish
  ```

- 引导安装

  > [GRUB - wiki](https://wiki.ArchLinuxcn.org/wiki/GRUB)

  - UEFI 系统

  ```bash
   sudo grub-install --target=x86_64-efi --efi-direcotry=/boot/efi --bootloader-id=GRUB
  ```

  - BIOS 系统
    > 当上条指令无法正常使用时启用
    > 选择安装 **GRUB** 的硬盘(通常为efi分区存在的硬盘)

  ```bash
   sudo grub-install --recheck /dev/<你efi分区的硬盘>
  ```

- 引导配置

  - 启用双系统
    > 将最后一行的注释去掉，启用os-prober检测双系统

  ```bash
   sudo nvim /etc/default/grub
  ```

  - 更新引导

    > 如果之前为Arch创建了单独的EFI，那么现在将Windows的EFI分区挂载到任意目录 例如(/mnt)
    > 运行sudo os-prober看看能不能检测到windows
    > 未检测到windows重启进入系统再运行一遍即可

  ```bash
   sudo grub-mkconfig -o /boot/grub/grub.cfg
  ```

# 结束安装

```bash
   Ctrl+D 退出登陆
   umount -R /mnt 取消挂载
   reboot 重启
```
