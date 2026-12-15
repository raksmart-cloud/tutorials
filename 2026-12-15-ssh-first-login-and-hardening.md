# First Login & Basic Security Hardening (SSH) 初次登录与基础安全加固

**Applies to:** Ubuntu / Debian（apt 系）为主，RHEL 系差异已标注 · **Difficulty:** beginner · **Time:** ~15 min

> 说明：本篇为标准做法整理，发布前未在 RAKsmart 实例上实测；欢迎按你的系统版本开 issue 反馈差异。

## 1. Connect for the first time 首次连接

After your server is provisioned, RAKsmart emails you the IP, username and password. Connect:

```bash
ssh root@YOUR_SERVER_IP
# 输入邮件中的初始密码；输入时屏幕不会显示字符，是正常现象
```

## 2. Update the system 更新系统

```bash
apt update && apt upgrade -y        # Ubuntu / Debian
# yum update -y                     # CentOS / AlmaLinux
```

## 3. Create a non-root user 创建普通用户

```bash
adduser deploy                      # 设置强密码
usermod -aG sudo deploy            # 赋予 sudo 权限
```

## 4. Add SSH key authentication 配置密钥登录（推荐）

On **your local machine** (not the server):

```bash
ssh-keygen -t ed25519
ssh-copy-id deploy@YOUR_SERVER_IP
```

Test key login **before** disabling password auth — do not skip this. 禁用密码登录前务必先验证密钥能登录。

## 5. Harden SSH 加固 SSH

```bash
sudo nano /etc/ssh/sshd_config
```

Set these values:

```text
PermitRootLogin no
PasswordAuthentication no
```

Then restart:

```bash
sudo systemctl restart ssh        # Ubuntu / Debian 全系（服务名是 ssh）
sudo systemctl restart sshd       # CentOS / AlmaLinux / Rocky（服务名是 sshd）
```

⚠️ **Keep your current SSH session open** while testing the new one — if settings are wrong you can still fix them. 修改后保持旧会话不断开，另开新会话测试，防止把自己锁在外面。

## 6. Firewall & fail2ban 防火墙与防爆破

```bash
sudo apt install -y ufw fail2ban
sudo ufw allow OpenSSH
sudo ufw enable
sudo systemctl enable --now fail2ban
```

## ✅ Verify 验证

```bash
sudo ufw status                    # 防火墙规则生效
sudo fail2ban-client status sshd   # 防爆破已启用
```

---
**Troubleshooting 遇到问题：** open an issue in this repository with your OS version and the exact error output. 请附系统版本与完整报错。
