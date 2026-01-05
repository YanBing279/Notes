---
title: Linux基础学习笔记
date: 2026-01-04 14:30:00
tags:
  - Linux
  - 命令行
categories:
  - Linux
index_img: /img/default.png
excerpt: 记录一些基本的能用上的Linux命令，之后遇到新的命令会在这里更新。
---

# Linux基础学习笔记

记录一些基本的能用上的命令。之后假如遇到了什么新的命令会在这更新。

## 文件和目录操作

### 查看文件

```bash
# 查看文件内容
cat filename

# 分页查看
less filename
more filename

# 查看文件头部
head -n 10 filename

# 查看文件尾部
tail -n 10 filename

# 实时查看日志
tail -f logfile
```

### 文件操作

```bash
# 复制文件
cp source dest

# 移动/重命名文件
mv oldname newname

# 删除文件
rm filename

# 删除目录
rm -rf dirname

# 创建目录
mkdir dirname

# 创建多级目录
mkdir -p path/to/dir
```

## 权限管理

```bash
# 修改文件权限
chmod 755 filename
chmod +x script.sh

# 修改文件所有者
chown user:group filename

# 递归修改权限
chmod -R 755 dirname
```

## 进程管理

```bash
# 查看进程
ps aux
ps -ef | grep process_name

# 杀死进程
kill PID
kill -9 PID

# 后台运行
nohup command &

# 查看端口占用
netstat -tlnp
lsof -i :port
```

## 网络相关

```bash
# 查看IP地址
ip addr
ifconfig

# 测试网络连通性
ping hostname

# 下载文件
wget url
curl -O url

# 查看路由
route -n
ip route
```

## 压缩解压

```bash
# tar.gz 压缩
tar -czvf archive.tar.gz dirname

# tar.gz 解压
tar -xzvf archive.tar.gz

# zip 压缩
zip -r archive.zip dirname

# zip 解压
unzip archive.zip
```

## 常用快捷键

| 快捷键 | 功能 |
|--------|------|
| Ctrl+C | 终止当前命令 |
| Ctrl+Z | 暂停当前命令 |
| Ctrl+D | 退出当前终端 |
| Ctrl+L | 清屏 |
| Ctrl+A | 光标移到行首 |
| Ctrl+E | 光标移到行尾 |
| Ctrl+R | 搜索历史命令 |

## 总结

这些是日常使用中最常用的 Linux 命令，熟练掌握这些命令可以大大提高工作效率。后续会继续补充更多实用的命令和技巧。

