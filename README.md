# 🔐 服务器入侵攻击取证分析

> 本仓库记录了对 Oracle Cloud ARM 实例 (129.146.128.34) 遭受 SSH 暴力破解入侵的完整取证分析。

## 📋 目录结构

```
intrusion-analysis/
├── malware/                 # 恶意程序样本
│   ├── apcid               # SSH 暴力破解 + 网络嗅探工具 (ELF ARM)
│   ├── fqyglncquj          # 僵尸网络控制端 (ELF ARM64)
│   ├── libudev.so          # 恶意程序副本 (伪装为系统库)
│   ├── gcc.sh              # 持久化 cron 脚本
│   └── *.b64               # Base64 编码备份
├── logs/                    # 相关日志
│   ├── intrusion_timeline.txt    # 入侵时间线日志
│   ├── auth_log_apr12_full.txt   # 4月12日完整认证日志
│   ├── syslog_malware.log        # 恶意程序相关 syslog
│   ├── btmp_failed_logins.txt    # 失败登录记录
│   └── malware_processes.txt     # 恶意进程信息
├── configs/                  # 相关配置文件
│   ├── root_authorized_keys.txt  # Root SSH 授权密钥
│   ├── ubuntu_authorized_keys.txt # Ubuntu SSH 授权密钥
│   ├── root_shadow.txt           # Root 密码哈希
│   └── listening_ports.txt        # 监听端口
├── report/                   # 攻击分析报告
│   └── ATTACK_REPORT.md     # 详细攻击分析报告
└── screenshots/              # 相关截图 (如有)
```

## 🎯 攻击概述

| 项目 | 详情 |
|------|------|
| **攻击时间** | 2026-04-12 11:21:49 (UTC) |
| **攻击者 IP** | 2.57.122.199 (初始破解) / 132.243.164.113 (实际控制) |
| **C2 服务器** | 141.98.10.115:1531 |
| **攻击向量** | SSH 密码暴力破解 |
| **根本原因** | root 账户密码极弱 + PasswordAuthentication 未禁用 |

## 🦠 恶意程序

### 1. apcid
- **类型**: SSH 暴力破解 + 网络嗅探 + MikroTik 攻击工具
- **架构**: ELF 32-bit ARM
- **MD5**: `b2fbabdc93f140626270fe12d4ebac8c`
- **进程数**: ~2032 个
- **危害**: 对外发起 SSH 暴力破解，成为攻击跳板

### 2. fqyglncquj
- **类型**: 僵尸网络控制端 + 下载器
- **架构**: ELF 64-bit ARM aarch64
- **MD5**: `9016e6288292e94d30de2f0750bc2608`
- **伪装名**: `[ttm_swap]`
- **危害**: 连接 C2 服务器，下载和部署恶意组件

### 3. libudev.so
- **类型**: 恶意程序副本/更新器
- **架构**: ELF 64-bit ARM aarch64
- **MD5**: `371f71c1a010d0185a00eebb5f603470`
- **危害**: 通过 cron 每 3 分钟执行，确保持久化

## 🔒 持久化机制

1. **Init.d 服务**: `/etc/init.d/fqyglncquj` + RC 软链接 (运行级别 1-5)
2. **Crontab**: `*/3 * * * * root /etc/cron.hourly/gcc.sh`
3. **自保护**: 程序内置代码自动恢复被删除的 cron 条目

## ⚠️ 免责声明

本仓库仅供**安全研究和教育目的**使用：

- 恶意程序样本仅用于**恶意软件分析**
- 攻击技术研究仅用于**防御和改进**
- 请勿将相关内容用于任何**非法用途**

**使用这些样本即表示您同意：**
1. 仅在受控环境 (如沙箱) 中进行分析
2. 不使用这些技术进行任何未经授权的渗透测试
3. 遵守所有适用的法律法规

## 📚 相关资源

- [详细攻击报告](./report/ATTACK_REPORT.md)
- [YARA 规则示例](./report/ATTACK_REPORT.md#八yara-规则-可用于检测)
- [IOC 指标](./report/ATTACK_REPORT.md#九ioc-入侵指标)

## 🔗 参考链接

- [SSH 安全加固指南](https://www.ssh.com/acrobot/ssh-hardening)
- [fail2ban 官方文档](https://www.fail2ban.org/)
- [ClamAV 恶意软件数据库](https://www.clamav.net/)

---

**创建时间**: 2026-04-18  
**许可证**: 仅供教育研究使用
