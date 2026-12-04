# JreKMS 认证服务系统 v1.0

智盾 WAF 的独立 KMS 激活认证服务。与 WAF 主程序**完全解耦**（独立目录、独立端口、独立数据库）。

## 一、启动

```bash
# 在 WAF 项目根目录，使用同一 venv
venv/Scripts/python.exe -m JreKMS.main

# 自定义端口/地址
venv/Scripts/python.exe -m JreKMS.main --host 127.0.0.1 --port 9010

# 仅初始化数据库（不启动服务）
venv/Scripts/python.exe -m JreKMS.main --init-admin
```

- Web 管理界面：`http://127.0.0.1:9010/`
- 默认监听：`127.0.0.1:9010`（环境变量 `JREKMS_HOST` / `JREKMS_PORT` 可覆盖）

### 首次登录

- 用户名：`admin`（环境变量 `JREKMS_ADMIN_USER` 可改）
- 密码：**首次启动随机生成并打印在控制台**（环境变量 `JREKMS_ADMIN_PASSWORD` 可预设）
- ⚠️ 登录后请立即在「系统设置」中修改密码

## 二、管理界面功能

| 模块 | 功能 |
|---|---|
| 概览 | 激活码总数/启用数/绑定机器数/累计认证次数 |
| 激活码管理 | 生成（备注名/认证密码/机器上限/过期时间）、启用/禁用、删除 |
| 机器绑定 | 查看绑定记录、解绑机器 |
| 审计日志 | 全部管理操作与认证成功/失败记录 |
| 系统设置 | 修改管理员密码 |

## 三、环境变量

| 变量 | 默认 | 说明 |
|---|---|---|
| `JREKMS_HOST` | `127.0.0.1` | 监听地址 |
| `JREKMS_PORT` | `9010` | 监听端口 |
| `JREKMS_DATA_DIR` | `JreKMS/data` | 数据库目录 |
| `JREKMS_ADMIN_USER` | `admin` | 初始管理员 |
| `JREKMS_ADMIN_PASSWORD` | （随机生成） | 初始密码，强烈建议启动后修改 |
| `JREKMS_MAX_MACHINES` | `1` | 新建激活码默认机器上限 |
| `JREKMS_SECRET` | （自动生成） | 会话签名密钥，生产建议显式设置 |

## 四、与智盾 WAF 的联动

### 激活流程

1. 启动 JreKMS，登录 Web 界面，生成一个激活码（可设置认证密码与机器上限）
2. 启动智盾 WAF —— 未激活时**所有路径强制跳转** `/activate`
3. 在激活页填写：JreKMS 服务器 IP/端口、激活码、认证密码
4. 激活页自动展示本机机器码（供管理员在 JreKMS 端核对）
5. WAF 向 JreKMS 发起认证 → 成功后写入 `data/activation.json` → 放行

### 激活文件

`data/activation.json`（权限 0600），包含：
```json
{
  "server_ip": "127.0.0.1",
  "server_port": 9010,
  "license_code": "JRE-XXXX-...",
  "auth_password": "...",
  "machine_code": "<128位硬件指纹>",
  "activated_at": "...",
  "verified_at": "...",
  "status": "active"
}
```

### 离线容错

- JreKMS 临时不可达时：若此前认证成功，进入 **72 小时宽限期**，不影响正常使用
- 宽限期外仍不可达 → 重新硬锁跳转激活页
- 激活码被明确禁用/删除（JreKMS 返回 403）→ **立即失效**，无宽限

## 五、专防 WAF（v2.0 新增）

`JreKMS/waf.py` 是认证服务专用 WAF，作为 Starlette 中间件最先执行：

| 防护 | 说明 |
|---|---|
| 激活码爆破 | 按 IP / 激活码 / 机器码三维限流 + 失败锁定（指数退避） |
| 管理员爆破 | 登录失败 10 次自动封禁 300s，逐档翻倍至 1 小时 |
| 质询端点保护 | 独立限流 10 次/分钟，防解密预言机滥用 |
| 请求合法性 | 路径穿越、控制字符、扫描扩展名、超长路径/头/体、Host/Origin 校验 |
| IP 信誉 | 临时封禁、白名单（环境变量或代码注入） |
| 审计链 | 全部拦截写入 JreTioe AuditChain 哈希链，篡改可检出 |
| fail-closed | WAF 自身异常时返回 503，绝不放行 |

可通过环境变量调节：`JREKMS_WAF_ENABLED`、`JREKMS_WAF_AUTH_RATE`、
`JREKMS_WAF_CHALLENGE_RATE`、`JREKMS_WAF_LOGIN_RATE`、`JREKMS_WAF_FAIL_LOCK`
等。测试见 `tests/_jrekms_waf_check.py`（12 条）。

## 六、安全设计

- 管理员密码 JreTioe KDF（`JT1$` 前缀，96 轮；兼容旧 PBKDF2 哈希）+ 随机盐
- 激活码只存 JreTioe 摘要（`JT1$` 前缀；兼容旧 SHA-256 哈希），数据库泄露无法直接复用
- 激活码绑定机器码（一码默认一机），支持解绑
- 认证 API 单 IP 限流 60 次/分钟，防暴破
- `POST /api/official/challenge`：JreKMiro 质询-响应端点，解密 256-bit 随机数并返回明文，
  用于证明服务器持有官方密钥；使用 JreTioe seal 认证封装，走同一限流，context 白名单校验
- 全部管理操作 + 认证结果写入审计日志
- WAF 激活门禁 fail-closed：模块异常时按未激活处理，绝不放任未授权实例对外服务
- 生产部署须注入 `JREKMIRO_TRUST_ANCHOR`（hex），与 JreKMiro 保持一致；缺省为开发占位锚

## 七、验证

JreKMS 与激活门禁的回归测试位于 `tests/_jrekms_activation_check.py`（独立脚本，
不纳入默认 pytest 收集 —— 其 FastAPI TestClient 与项目 pytest-asyncio=auto
配置存在 event loop scope 冲突，会影响其它异步测试模块）：

```bash
venv/Scripts/python.exe -m pytest tests/_jrekms_activation_check.py -q --basetemp=_pytest_tmp_jre
```

覆盖：管理员登录、激活码生命周期（创建/认证/一机一码/解绑/禁用）、
硬锁门禁、白名单、离线宽限期、激活文件读写、鉴权豁免清单。

## 八、目录结构

```
JreKMS/
├── __init__.py      包标识
├── config.py        配置（环境变量）
├── database.py      SQLite 持久化 + 密码学
├── app.py           FastAPI 应用 + API
├── main.py          启动入口
├── README.md        本文档
├── static/          Web 管理界面
│   ├── index.html
│   ├── css/style.css
│   └── js/app.js
└── data/            SQLite 数据库（运行时生成）
    └── jrekms.db
```

Copyright © 2026 左熙宇. All Rights Reserved.
