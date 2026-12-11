# Day01 · 项目环境 Linux

服务器侧数据库、中间件、容器几乎都跑在 Linux 上。学 Linux 不是背历史，而是能远程登录、装软件、查日志、部署服务——后续 Docker / 安心保部署都建立在这上面。

**学习方法**：多敲命令，不会就问 AI，对照 `man` / `--help`。

## 学习目标

- 分清内核 vs 发行版，看懂基本目录结构
- 熟练：目录/文件、权限、查找、打包、进程、网络、包管理
- 会用 SSH 远程操作；会装 UV / MySQL / Nginx 一类基础软件
- 理解 systemd 启停服务与简单部署思路

---

## 核心内容

### 1. 为什么学 Linux

| 场景 | 说明 |
|------|------|
| 企业部署 | MySQL、Redis、MQ、Nginx 多在 Linux |
| 远程运维 | SSH 连服务器执行安装与排障 |
| 容器底座 | Docker 镜像默认 Linux 用户态 |

### 2. 内核与发行版

- **内核**：管硬件与进程，由 Linus 团队维护
- **发行版**：内核 + 软件包 + 工具链（CentOS / Ubuntu / Debian…）
- 开发常用：**Ubuntu LTS** 或课程环境指定发行版

```mermaid
flowchart TB
  App[应用程序] --> Shell[Shell 命令解释]
  Shell --> Kernel[Linux 内核]
  Kernel --> HW[CPU / 磁盘 / 网卡]
  FS[文件系统 ext4 等] --> Kernel
```

### 3. 目录结构（必记）

| 路径 | 用途 |
|------|------|
| `/` | 根 |
| `/home` | 用户目录 |
| `/etc` | 配置 |
| `/var` | 日志、可变数据 |
| `/usr` | 用户程序 |
| `/opt` | 第三方软件 |
| `/tmp` | 临时文件 |
| `/root` | root 家目录 |

### 4. 常用命令速查

**目录与文件**

```bash
pwd / ls -lah / cd / mkdir -p / rm -rf（慎用）
touch / cp -r / mv / cat / less / head / tail -f
```

**权限**

```bash
ls -l          # 看 rwx 与属主
chmod 755 a.sh # 改权限
chown user:group file
```

| 符号 | 含义 | 数字 |
|------|------|------|
| r | 读 | 4 |
| w | 写 | 2 |
| x | 执行 | 1 |

**查找与压缩**

```bash
find /path -name "*.log"
grep -R "ERROR" /var/log/
tar -czvf app.tgz app/     # 打包
tar -xzvf app.tgz          # 解压
```

**进程与服务**

```bash
ps aux | grep nginx
top / htop
kill -9 <pid>
systemctl start|stop|status|enable nginx
```

**网络**

```bash
ip a / ss -lntp / curl -I http://127.0.0.1
```

**包管理（Debian/Ubuntu）**

```bash
sudo apt update && sudo apt install -y <pkg>
```

### 5. SSH 远程

```bash
ssh user@host
scp ./file user@host:/path/
```

要点：先通网络与防火墙；密钥登录比密码更安全。

### 6. 软件安装与项目部署要点

- **UV**：现代 Python 包/环境工具（后续项目会用）
- **MySQL**：`systemctl` 管理；改 `/etc/mysql/...` 后重启
- **Nginx**：反向代理前端/静态资源；配置在 `sites-available`

部署单体应用的通用步骤：装运行时 → 放代码 → 配环境变量 → systemd 托管 → Nginx 反代。

---

## Mermaid：开发机到服务器

```mermaid
sequenceDiagram
  participant Dev as 开发机
  participant SSH as SSH
  participant Srv as Linux 服务器
  Dev->>SSH: ssh user@host
  SSH->>Srv: 交互 shell
  Dev->>Srv: 安装软件 / 拉代码 / systemctl
  Srv-->>Dev: 日志与端口服务
```

---

## 要点小结

1. 发行版 = 内核 + 生态；选稳定 LTS 即可。
2. 目录分工记熟，排障先看 `/var/log` 与 `systemctl status`。
3. 权限三位数字、属主属组是安全基础。
4. 服务用 systemd 管，别依赖前台挂着跑。

---

## 常见坑

1. `rm -rf /` 或路径写错 → 灾难；先 `ls` 再删。
2. 防火墙未放行 22/80/443 → SSH/站点连不上。
3. 用 root 跑一切 → 权限过大；业务进程用普通用户。
4. 只改配置不重启服务 → 以为没生效。
5. Windows 路径习惯带到 Linux（`\`、盘符）→ 脚本失败。
