---
layout: single
title: "Linux 常用命令速查：文件管理、磁盘空间、进程与网络排查"
slug: "linux-common-commands-guide"
excerpt: "整理 Linux 日常使用中最常见的命令，覆盖目录与文件管理、文本检索、磁盘空间分析、进程服务、网络排查、权限、压缩和软件包管理，并附带可直接使用的命令示例。"
categories: 技术 Linux
tags: [Linux, Shell, 命令行, 文件管理, 磁盘空间, 系统管理, 网络排查]
hidden: false
---

Linux 的很多日常操作都可以通过命令行完成。无论是登录远程服务器、管理文件、检查磁盘空间，还是排查网络和服务故障，掌握一组常用命令都能明显提高效率。

本文按照实际使用场景整理 Linux 常用命令，并给出可以直接复制使用的示例。命令以常见的 Bash Shell 和 GNU 工具为主，软件包管理部分以 Debian/Ubuntu 和 RHEL 系发行版为例。

> 说明：示例中的 `$` 表示普通用户的命令提示符，不需要输入；需要管理员权限时再根据实际情况使用 `sudo`。

## 1. 目录与基本信息

### 1.1 查看当前位置

```bash
pwd
```

显示当前所在目录的绝对路径。

### 1.2 查看目录内容

```bash
ls
ls -l
ls -lh
ls -lah
```

常用参数：

| 参数 | 作用 |
| --- | --- |
| `-l` | 使用详细列表格式，显示权限、所有者、大小和时间 |
| `-a` | 显示隐藏文件，包括以点号开头的文件 |
| `-h` | 文件大小使用 KB、MB、GB 等易读单位 |
| `-t` | 按修改时间排序 |
| `-S` | 按文件大小排序，较大的文件排在前面 |

例如，查看当前目录下所有文件的详细信息：

```bash
ls -lah
```

按文件大小从大到小查看：

```bash
ls -lhS
```

### 1.3 切换目录

```bash
cd /home
cd ..
cd ~
cd -
```

- `cd /home`：进入指定目录；
- `cd ..`：返回上一级目录；
- `cd ~`：进入当前用户的家目录；
- `cd -`：返回上一次所在的目录。

### 1.4 创建目录与文件

```bash
mkdir project
mkdir -p project/src/config
touch notes.txt
```

`mkdir -p` 可以递归创建多级目录，即使上级目录尚不存在也可以创建。

### 1.5 查看系统和用户信息

```bash
whoami
id
hostname
hostnamectl
uname -a
date
```

| 命令 | 作用 |
| --- | --- |
| `whoami` | 当前登录用户名 |
| `id` | 用户 UID、主组和附加组 |
| `hostname` | 主机名 |
| `hostnamectl` | 主机名及系统相关信息 |
| `uname -a` | 内核和系统架构等信息 |
| `date` | 当前系统日期和时间 |

## 2. 文件与目录管理

### 2.1 复制文件

```bash
cp source.txt backup.txt
cp file.txt /home/user/
cp -r source_dir target_dir
cp -a source_dir backup_dir
```

- `cp`：复制文件；
- `cp -r`：递归复制目录；
- `cp -a`：归档复制，尽可能保留权限、时间戳、符号链接等属性。

### 2.2 移动或重命名

```bash
mv old.txt new.txt
mv file.txt /home/user/
mv old_dir new_dir
```

`mv` 既可以移动文件，也可以通过修改目标名称实现重命名。

### 2.3 删除文件和目录

```bash
rm file.txt
rm -i file.txt
rm -r old_dir
rmdir empty_dir
```

- `rm`：删除文件；
- `rm -i`：删除前逐项确认；
- `rm -r`：递归删除目录及其内容；
- `rmdir`：删除空目录。

**特别注意：** Linux 命令行中的 `rm` 通常不会把文件放入回收站。执行 `rm -r`、尤其是带有 `sudo` 的删除命令前，应先确认目标路径。不要把来源不明的 `rm -rf` 命令直接复制到终端执行。

### 2.4 创建软链接

```bash
ln -s /source/path /target/link
```

创建一个指向原始文件或目录的符号链接。删除符号链接本身通常不会删除它指向的原始内容。

## 3. 查看文件内容与搜索

### 3.1 查看文件内容

```bash
cat file.txt
less file.txt
head -n 20 file.txt
tail -n 20 file.txt
tail -f app.log
```

| 命令 | 作用 |
| --- | --- |
| `cat` | 输出文件内容，适合较短文件 |
| `less` | 分页查看，可搜索和上下翻页 |
| `head -n 20` | 查看文件前 20 行 |
| `tail -n 20` | 查看文件最后 20 行 |
| `tail -f` | 持续跟踪文件新增内容，常用于观察日志 |

使用 `less` 时，可以按 `/关键词` 搜索，按 `n` 跳到下一个匹配项，按 `q` 退出。

### 3.2 使用 grep 搜索文本

```bash
grep "error" app.log
grep -n "error" app.log
grep -i "error" app.log
grep -Rni "error" /var/log
```

常用参数：

- `-n`：显示匹配内容所在行号；
- `-i`：忽略大小写；
- `-R`：递归搜索目录；
- `-v`：显示不匹配的行。

例如，在日志目录中递归查找包含 error 的内容：

```bash
grep -Rni "error" /var/log
```

### 3.3 使用 find 查找文件

```bash
find /home -name "notes.txt"
find /home -type f -name "*.log"
find /home -type d -name "Downloads"
find /home -type f -size +1G
find /home -type f -mtime -7
```

常用条件：

| 参数 | 作用 |
| --- | --- |
| `-name` | 按名称匹配 |
| `-type f` | 只查找普通文件 |
| `-type d` | 只查找目录 |
| `-size +1G` | 查找大于 1 GB 的文件 |
| `-mtime -7` | 查找最近 7 天内修改过的文件 |

文件名匹配时，通常需要给包含通配符的模式加引号，例如 `"*.log"`，避免 Shell 提前展开。

### 3.4 查看文件属性和统计信息

```bash
file archive.bin
stat file.txt
wc -l app.log
```

- `file`：判断文件类型；
- `stat`：查看文件大小、权限、修改时间等详细属性；
- `wc -l`：统计文件行数。

## 4. 磁盘空间与文件大小分析

这是服务器日常维护中非常常用的一组命令。需要先区分两个概念：

- `df`：查看文件系统整体的空间使用情况；
- `du`：统计某个目录或文件实际占用的磁盘空间。

### 4.1 查看磁盘分区使用情况

```bash
df -h
df -hT
```

- `-h`：使用易读单位显示容量；
- `-T`：同时显示文件系统类型。

如果发现磁盘使用率很高，可以先用 `df -hT` 判断是哪个挂载点空间不足。

### 4.2 查看目录占用空间

```bash
du -sh /home
du -sh /var/log
du -sh *
```

- `-s`：只显示汇总结果，不逐层展开；
- `-h`：使用 KB、MB、GB 等易读单位。

### 4.3 查看 /home 下各个目录的大小（重点）

如果想知道 `/home` 下哪个用户目录占用空间最大，可以使用：

```bash
du -sh /home/* 2>/dev/null | sort -h
```

例如，输出可能是：

```text
120M    /home/test
2.4G    /home/user1
18G     /home/user2
```

这条命令可以拆开理解：

| 部分 | 作用 |
| --- | --- |
| `du` | 统计文件或目录占用的磁盘空间 |
| `-s` | 每个目标只输出一个汇总结果 |
| `-h` | 使用易读的容量单位 |
| `/home/*` | 匹配 `/home` 下的直接子项，包括普通文件和目录 |
| `2>/dev/null` | 将错误输出丢弃，例如权限不足时不显示错误 |
| `sort -h` | 按 KB、MB、GB 等容量大小排序 |

**排序结果默认从小到大，最大的目录在最后。** 如果想让最大的排在最前面，可以改成：

```bash
du -sh /home/* 2>/dev/null | sort -hr
```

注意：`/home/*` 是 Shell 通配符展开结果，默认不会匹配以点号开头的隐藏文件或隐藏目录。如果需要排查隐藏目录，也要单独检查。

另外，`2>/dev/null` 只是隐藏错误信息，并不会自动解决权限问题。排查磁盘空间时，如果怀疑有目录因为权限不足而没有统计完整，可以在确认权限和路径后使用：

```bash
sudo du -sh /home/* 2>/dev/null | sort -h
```

### 4.4 查找 /home 下占用空间最大的文件或目录

如果不只想看每个用户目录的汇总，而是想继续定位具体哪些内容占空间，可以执行：

```bash
du -ah /home 2>/dev/null | sort -h | tail -n 20
```

这条命令会列出 `/home` 下较大的文件和目录，最后显示 20 条较大的结果。

需要注意：目录大小包含其下级内容，因此一个大目录和它内部的大文件可能同时出现在结果中，并不是可以直接相加的独立占用量。

如果只想查找最大的 20 个普通文件，可以使用 GNU/Linux 常见的 GNU find 和 numfmt：

```bash
find /home -type f -printf '%s\t%p\n' 2>/dev/null \
  | sort -nr \
  | head -n 20 \
  | numfmt --field=1 --to=iec
```

这里先按文件的字节数排序，再输出最大的 20 个文件，并把字节数转换为易读单位。

### 4.5 查看磁盘、分区和内存

```bash
lsblk
lsblk -f
free -h
```

- `lsblk`：查看磁盘和分区结构；
- `lsblk -f`：额外显示文件系统类型、UUID 和挂载点；
- `free -h`：查看内存和 Swap 使用情况。

## 5. 进程与系统服务管理

### 5.1 查看进程

```bash
ps aux
top
pgrep -af python
```

- `ps aux`：列出当前系统进程；
- `top`：动态查看 CPU、内存和进程占用；
- `pgrep -af`：根据名称或命令行查找进程。

如果系统安装了 `htop`，也可以使用它交互式查看进程：

```bash
htop
```

### 5.2 结束进程

```bash
kill 1234
kill -15 1234
kill -9 1234
```

通常建议先使用 `kill -15`，向进程发送正常终止信号，让它有机会完成清理工作。

只有进程无法正常退出时，才考虑使用 `kill -9` 强制结束。强制结束可能导致程序来不及保存状态或清理临时资源。

### 5.3 使用 systemctl 管理服务

适用于使用 systemd 的 Linux 系统：

```bash
systemctl status ssh
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl enable ssh
sudo systemctl disable ssh
```

| 命令 | 作用 |
| --- | --- |
| `status` | 查看服务状态 |
| `start` | 启动服务 |
| `stop` | 停止服务 |
| `restart` | 重启服务 |
| `enable` | 设置开机自动启动 |
| `disable` | 取消开机自动启动 |

不同发行版的服务名称可能不同。例如，SSH 服务在 Debian/Ubuntu 上通常叫 `ssh`，在部分 RHEL 系发行版上则叫 `sshd`。

### 5.4 查看服务日志

```bash
journalctl -u ssh
journalctl -u ssh -n 100 --no-pager
journalctl -u ssh -f
```

- `-u`：指定服务；
- `-n 100`：显示最近 100 行；
- `--no-pager`：不进入分页界面；
- `-f`：持续跟踪新日志。

## 6. 网络排查常用命令

### 6.1 查看网卡和 IP 地址

```bash
ip addr
ip -br addr
```

查看网卡、IP 地址和接口状态。较短的输出可以使用 `ip -br addr`。

### 6.2 查看路由表

```bash
ip route
ip route get 8.8.8.8
```

- `ip route`：查看路由表；
- `ip route get`：查看访问某个目标地址时，内核实际选择的路由和出口接口。

### 6.3 测试网络连通性

```bash
ping -c 4 8.8.8.8
ping -c 4 example.com
```

`-c 4` 表示发送 4 次请求后停止。

如果 IP 地址可以 ping 通，但域名无法解析，可以进一步检查 DNS。

### 6.4 查看端口监听情况

```bash
ss -tuln
sudo ss -tulpen
```

常用参数：

- `-t`：TCP；
- `-u`：UDP；
- `-l`：只显示监听状态；
- `-n`：显示数字地址和端口；
- `-p`：显示关联进程；
- `-e`：显示扩展信息。

例如，检查 22 端口是否正在监听：

```bash
sudo ss -tulpen | grep ':22'
```

### 6.5 测试 HTTP/HTTPS 服务

```bash
curl -I https://example.com
curl -v https://example.com
wget https://example.com/file.zip
```

- `curl -I`：只获取 HTTP 响应头；
- `curl -v`：显示更详细的连接过程；
- `wget`：下载网络文件。

### 6.6 查询域名解析结果

```bash
getent hosts example.com
dig example.com
nslookup example.com
```

其中 `dig` 和 `nslookup` 可能需要额外安装 DNS 查询工具包。Debian/Ubuntu 上通常可以安装：

```bash
sudo apt install dnsutils
```

## 7. 文件权限与用户管理

### 7.1 查看权限

```bash
ls -l
```

示例：

```text
-rwxr-xr-- 1 user group 1024 Dec 22 10:00 script.sh
```

权限部分可以分为三组：

- 文件所有者（user）；
- 所属用户组（group）；
- 其他用户（others）。

其中：

- `r`：读取；
- `w`：写入；
- `x`：执行。

### 7.2 修改文件权限

```bash
chmod u+x script.sh
chmod 644 file.txt
chmod 755 script.sh
```

常见数字权限：

| 权限 | 含义 |
| --- | --- |
| `644` | 所有者可读写，其他用户只读 |
| `755` | 所有者可读写执行，其他用户可读和执行 |
| `600` | 只有所有者可读写 |
| `700` | 只有所有者可读写执行 |

### 7.3 修改文件所有者

```bash
sudo chown user:group file.txt
sudo chown -R user:group project/
```

`-R` 表示递归修改目录及其内容。使用递归权限或所有者修改命令时，要特别确认路径，避免影响系统文件。

### 7.4 使用 sudo

```bash
sudo command
```

使用当前用户的授权权限执行指定命令。不要为了省事而把所有操作都放在 `sudo` 下执行，尤其要谨慎处理删除、权限修改和磁盘操作。

## 8. 压缩与解压

### 8.1 使用 tar.gz 压缩

```bash
tar -czvf archive.tar.gz directory/
```

参数含义：

- `-c`：创建归档；
- `-z`：使用 gzip 压缩；
- `-v`：显示处理过程；
- `-f`：指定归档文件名。

### 8.2 解压 tar.gz

```bash
tar -xzvf archive.tar.gz
tar -xzvf archive.tar.gz -C /target/path
```

`-C` 用于指定解压目标目录。

### 8.3 查看压缩包内容

```bash
tar -tzf archive.tar.gz
```

只列出归档内容，不实际解压。

### 8.4 ZIP 文件

```bash
zip -r archive.zip directory/
unzip archive.zip
unzip -l archive.zip
```

如果系统没有相关命令，可以根据发行版安装 `zip` 和 `unzip`。

## 9. 软件包管理

不同 Linux 发行版使用的软件包管理器不同，下面列出最常见的两类。

### 9.1 Debian / Ubuntu：apt

```bash
sudo apt update
sudo apt upgrade
sudo apt install package-name
sudo apt remove package-name
sudo apt autoremove
```

| 命令 | 作用 |
| --- | --- |
| `apt update` | 更新软件包索引 |
| `apt upgrade` | 升级已安装的软件包 |
| `apt install` | 安装软件包 |
| `apt remove` | 卸载软件包 |
| `apt autoremove` | 清理不再需要的依赖 |

注意：`apt update` 更新的是软件包索引，并不等于升级系统中的软件。

### 9.2 RHEL / Fedora：dnf

```bash
sudo dnf check-update
sudo dnf install package-name
sudo dnf remove package-name
sudo dnf upgrade
```

实际使用时应根据发行版选择对应的软件包管理器，不要直接混用不同发行版的安装命令。

## 10. SSH 远程连接与文件传输

### 10.1 SSH 登录远程主机

```bash
ssh username@192.168.1.100
ssh -p 2222 username@192.168.1.100
```

第二条命令通过指定的 2222 端口连接。

### 10.2 使用 scp 复制文件

本地文件上传到远程主机：

```bash
scp ./file.txt username@192.168.1.100:/home/username/
```

从远程主机下载文件：

```bash
scp username@192.168.1.100:/home/username/file.txt ./
```

复制整个目录时增加 `-r`：

```bash
scp -r ./project username@192.168.1.100:/home/username/
```

## 11. Shell 管道与重定向

很多 Linux 命令可以组合使用。理解管道和重定向，能让命令发挥更大的作用。

### 11.1 管道：|

将前一个命令的标准输出交给后一个命令处理：

```bash
ps aux | grep python
du -sh /home/* | sort -h
```

### 11.2 输出重定向

```bash
command > output.txt
command >> output.txt
```

- `>`：将标准输出写入文件，原有内容会被覆盖；
- `>>`：将标准输出追加到文件末尾。

### 11.3 错误输出重定向

```bash
command 2> error.log
command 2>/dev/null
```

数字 `2` 表示标准错误输出（stderr）。因此：

```bash
du -sh /home/* 2>/dev/null | sort -h
```

表示只把错误输出丢弃，正常结果仍然通过管道传给 `sort`。

### 11.4 组合执行命令

```bash
command1 && command2
command1 || command2
```

- `&&`：前一条命令成功后才执行后一条；
- `||`：前一条命令失败后才执行后一条。

例如：

```bash
mkdir -p backup && cp -a project backup/
```

先创建备份目录，创建成功后再复制文件。

### 11.5 查看上一条命令的退出状态

```bash
echo $?
```

通常返回 `0` 表示成功，非 `0` 表示出现错误或其他非成功状态。具体含义由对应命令决定。

## 12. 常用命令速查表

| 使用场景 | 命令 | 用途 |
| --- | --- | --- |
| 当前目录 | `pwd` | 查看当前路径 |
| 查看文件 | `ls -lah` | 查看所有文件及详细信息 |
| 切换目录 | `cd` | 进入其他目录 |
| 创建目录 | `mkdir -p` | 创建多级目录 |
| 复制文件 | `cp -a` | 复制并保留属性 |
| 删除文件 | `rm -i` | 确认后删除 |
| 查看文本 | `less` | 分页查看文件 |
| 搜索文本 | `grep -Rni` | 递归搜索关键字 |
| 查找文件 | `find` | 按条件查找文件 |
| 磁盘使用率 | `df -hT` | 查看文件系统容量 |
| 目录大小 | `du -sh` | 查看目录占用 |
| 排序 | `sort -h` | 按易读容量排序 |
| 磁盘结构 | `lsblk -f` | 查看磁盘和分区 |
| 内存 | `free -h` | 查看内存使用情况 |
| 进程 | `ps aux` | 查看系统进程 |
| 端口 | `ss -tulpen` | 查看监听端口 |
| 路由 | `ip route` | 查看路由表 |
| 网络测试 | `ping` | 测试网络连通性 |
| 服务 | `systemctl` | 管理系统服务 |
| 日志 | `journalctl` | 查看 systemd 日志 |
| 压缩 | `tar -czvf` | 创建 tar.gz 压缩包 |
| 远程登录 | `ssh` | 连接远程 Linux 主机 |

## 13. 初学者使用建议

刚开始使用 Linux，不需要一次记住所有命令。可以按照下面的顺序逐步熟悉：

1. **先掌握目录操作：** `pwd`、`ls`、`cd`、`mkdir`、`cp`、`mv`。
2. **再熟悉文件查看和搜索：** `cat`、`less`、`tail`、`grep`、`find`。
3. **学会查看系统资源：** `df`、`du`、`free`、`top`、`ps`。
4. **掌握基本排障：** `ip`、`ping`、`ss`、`curl`、`journalctl`。
5. **最后学习命令组合：** 管道、重定向、条件执行和 Shell 脚本。

遇到不熟悉的命令，可以先查看帮助：

```bash
command --help
man command
```

例如：

```bash
du --help
man du
```

其中 `man` 是 Linux 的手册系统。阅读手册时按 `q` 退出。

**最后记住一个原则：** 对于删除文件、修改权限、修改磁盘分区和系统服务等可能影响系统状态的操作，先确认命令参数和目标路径，再执行。日常排查时，优先使用只读查询命令，确认问题后再进行修改。
