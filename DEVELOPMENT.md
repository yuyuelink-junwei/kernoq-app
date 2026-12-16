# Kernoq 开发文档

> 多协议网络代理 App · 内核 sing-box · 自建后台 + 面板 API 备用

---

## 1. 项目概述

| 项目 | 说明 |
|---|---|
| 软件名称 | Kernoq |
| 目标平台 | Android（第一期）→ Windows / iOS / macOS |
| 代理内核 | sing-box（libbox） |
| 客户端框架 | Flutter（推荐，可参考 Hiddify 结构）或 原生 Kotlin |
| 后台 | 自建 Web 管理后台 + REST API |
| 备用对接 | 保留第三方面板 API 适配层（Xboard / V2Board 等） |

### 核心功能

1. 邮箱注册 / 登录（后台可开关注册）
2. **官方固定节点：后台直接编辑并推送到客户端**
3. 用户自行添加第三方订阅（Clash / base64 / sing-box / 单节点链接）
4. 多协议支持：VLESS(Reality)、VMess、Trojan、Shadowsocks、Hysteria2、TUIC、WireGuard、AnyTLS
5. 节点测速、自动选择、手动选择
6. 分流规则（直连 / 代理 / 拦截）：**后台可配置官方规则，软件内用户也可添加自定义规则**；DNS、TUN
7. 套餐 / VIP 体系，决定可见节点与有效期
8. Web 后台：用户、节点、套餐、订单、系统设置
9. **预留面板 API 模式**，可随时切换为面板作为数据源

---

## 2. 整体架构

```
┌──────────────────────────┐
│        Kernoq 客户端       │
│  UI 层 (Flutter)          │
│  ├ 账号模块 / 节点模块 / 订阅模块 / 设置 │
│  Core 层                   │
│  ├ 订阅解析器 → sing-box 配置生成器   │
│  └ libbox (sing-box 内核) + VPN Service │
└─────────────┬────────────┘
              │ HTTPS (JWT + 签名)
┌─────────────▼────────────┐
│        Kernoq 后端 API     │
│  Auth / User / Plan / Node / Config / Admin │
│  ┌──────────────────────┐ │
│  │ Provider 适配层        │ │
│  │  ├ LocalProvider（自建，默认）│ │
│  │  └ PanelProvider（面板 API，备用）│ │
│  └──────────────────────┘ │
└─────────────┬────────────┘
              │
        PostgreSQL / MySQL + Redis
              │
┌─────────────▼────────────┐
│       Web 管理后台 (Vue/React) │
└──────────────────────────┘
```

### 推荐技术栈

| 层 | 选型 |
|---|---|
| 后端 | Node.js (NestJS) 或 Go (Gin)，二选一 |
| 数据库 | PostgreSQL + Redis |
| 后台前端 | Vue3 + Element Plus（或 React + Ant Design） |
| 客户端 | Flutter + sing-box libbox（Platform Channel） |
| 部署 | Docker Compose + Nginx + HTTPS |

---

## 3. 内核方案

**采用 sing-box。** 客户端统一把各种订阅/节点解析为内部 Node 模型，再生成 sing-box JSON 配置。

- 许可证为 GPLv3，分发时需留意开源合规
- Android：集成 libbox，使用 VpnService 提供 TUN
- iOS：Network Extension（需 Apple 开发者账号，VPN 类审核严格）
- Windows/macOS：sing-box 二进制 + 提权 TUN 或系统代理

---

## 4. 节点数据源设计（重点）

### 4.1 两种来源

| 类型 | 来源 | 谁维护 | 客户端标记 |
|---|---|---|---|
| 官方固定节点 | 后台编辑 → 推送 | 管理员 | `source=official` |
| 用户自定义订阅 | 用户添加订阅链接 | 用户 | `source=custom` |

官方节点只读，用户不可导出明文（见安全章节）；自定义节点用户可自由增删。

### 4.2 官方固定节点：后台编辑直接推送

**流程：**

1. 管理员在后台新增 / 修改 / 排序 / 下线节点
2. 点击「发布」，后台生成新的 **配置版本号**（`config_version`，单调递增）
3. 客户端通过以下方式拿到更新：
   - 启动时、回到前台时拉取 `GET /api/v1/nodes/sync?since={version}`
   - 定时轮询（建议 15–30 分钟）
   - 可选：FCM / WebSocket 实时通知（有新版本时触发拉取）
4. 后端按用户套餐等级过滤后返回节点列表，客户端本地缓存并生效

**关键设计：**

- 节点按 **套餐等级 / 分组** 授权，后端下发前过滤，客户端拿不到无权限节点
- 支持 **增量同步**：返回 `added / updated / removed` 三个列表
- 发布前可 **预览 / 保存草稿**，支持一键回滚到历史版本
- 节点有状态：`online / offline / maintenance`，可设置公告
- 后台可批量导入（粘贴分享链接、订阅链接、sing-box JSON）

**同步接口示例：**

```json
GET /api/v1/nodes/sync?since=128

{
  "version": 131,
  "full": false,
  "added":   [ { "id": 21, "name": "HK-01", "protocol": "vless", "group": "vip", ... } ],
  "updated": [ { "id": 7,  "name": "JP-02", ... } ],
  "removed": [ 3, 9 ],
  "announcement": "今晚 2:00 维护",
  "signature": "..."
}
```

### 4.3 保留面板 API 备用

通过 **Provider 适配层** 实现，业务代码只依赖接口，不关心数据来自哪里。

```ts
interface NodeProvider {
  login(email, password): Promise<Session>
  getUserInfo(session): Promise<UserInfo>      // 套餐、到期、流量
  getNodes(session): Promise<Node[]>           // 节点列表
  getSubscribeUrl(session): Promise<string>    // 订阅链接
}
class LocalProvider implements NodeProvider {}  // 自建数据库（默认）
class PanelProvider implements NodeProvider {}  // Xboard / V2Board API（备用）
```

- 后台「系统设置」中增加：`provider_mode = local | panel`
- 面板模式配置项：面板地址、API 路径、认证方式、字段映射
- 切换 provider 不需要改客户端，客户端只调用 Kernoq 后端统一接口
- 面板返回的订阅内容统一走订阅解析器，转成内部 Node 模型

---

## 5. 数据库设计

### users
| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint PK | |
| email | varchar unique | |
| password_hash | varchar | argon2 / bcrypt |
| status | enum | active / banned |
| plan_id | bigint | 当前套餐 |
| plan_expire_at | datetime | VIP 到期时间 |
| traffic_total / traffic_used | bigint | 流量（可选） |
| device_limit | int | 设备数限制 |
| role | enum | user / admin |
| invite_code / invited_by | varchar | 邀请（可选） |
| created_at, last_login_at | datetime | |

### plans
| 字段 | 说明 |
|---|---|
| id, name, price, duration_days | 基础信息 |
| traffic_limit, device_limit | 限制 |
| node_group_ids (json) | 可用的节点分组 |
| is_visible, sort | 是否展示、排序 |

### node_groups
| 字段 | 说明 |
|---|---|
| id, name, sort | 如：免费组、VIP 组、游戏专线 |

### nodes
| 字段 | 说明 |
|---|---|
| id, group_id, name, sort | |
| protocol | vless / vmess / trojan / ss / hysteria2 / tuic / wireguard / anytls |
| address, port | |
| config (json, 加密存储) | 协议参数（uuid、密码、Reality、传输层、TLS 等） |
| tags, region, rate | 标签、地区、倍率 |
| status | online / offline / maintenance |
| updated_at | |

### config_versions
| 字段 | 说明 |
|---|---|
| version | 自增版本号 |
| snapshot (json) | 该版本节点快照，用于回滚 |
| published_by, published_at, remark | |

### orders
| 字段 | 说明 |
|---|---|
| id, user_id, plan_id, amount, status, pay_method, trade_no, created_at | |

### redeem_codes
| 字段 | 说明 |
|---|---|
| code, plan_id, duration_days, used_by, used_at, expire_at | 兑换码开通 VIP |

### system_settings（键值表）
| key | 说明 |
|---|---|
| allow_register | **是否开放注册** |
| register_require_email_verify | 注册是否需要邮箱验证 |
| provider_mode | local / panel |
| panel_config | 面板 API 配置（加密） |
| announcement | 全局公告 |
| min_client_version | 强制更新版本 |
| maintenance_mode | 维护模式 |

### routing_rules（后台官方规则）
| 字段 | 说明 |
|---|---|
| id, name, sort | 规则名称、优先级（数字越小越优先） |
| type | domain / domain_suffix / domain_keyword / ip_cidr / geoip / geosite / port / package_name / rule_set |
| value | 规则内容，支持多值（json 数组） |
| action | proxy / direct / block |
| outbound_group | action=proxy 时指定走哪个节点组（空=当前选中节点） |
| locked | 是否锁定（锁定后用户规则无法覆盖） |
| plan_ids (json) | 适用套餐（空=全部用户） |
| enabled | 启用状态，随 config_version 发布 |

### rule_sets（规则集）
| 字段 | 说明 |
|---|---|
| id, name, url, format, update_interval | 远程规则集（srs/json），客户端按间隔更新 |
| action, outbound_group, sort, enabled | 同上 |

### user_rules（用户自定义规则云备份，可选）
| 字段 | 说明 |
|---|---|
| id, user_id, type, value, action, outbound_group, sort, enabled, updated_at | 用户登录后可跨设备同步 |

### devices
| 字段 | 说明 |
|---|---|
| id, user_id, device_id, name, platform, last_active_at | 设备绑定与数量限制 |

### audit_logs
| 字段 | 说明 |
|---|---|
| id, admin_id, action, target, detail, ip, created_at | 后台操作日志 |

---

## 6. API 设计

统一前缀 `/api/v1`，鉴权使用 `Authorization: Bearer <JWT>`，Access Token 短期 + Refresh Token。

### 6.1 客户端 API

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | /app/config | 公开配置：是否开放注册、公告、最低版本 |
| POST | /auth/register | 注册（受 allow_register 控制） |
| POST | /auth/login | 登录 |
| POST | /auth/refresh | 刷新令牌 |
| POST | /auth/send-code | 发送邮箱验证码 |
| POST | /auth/reset-password | 找回密码 |
| GET | /user/info | 用户信息、套餐、到期、流量 |
| GET | /user/devices | 设备列表 |
| DELETE | /user/devices/:id | 移除设备 |
| GET | /plans | 套餐列表 |
| POST | /orders | 创建订单 |
| POST | /redeem | 兑换码 |
| GET | /nodes/sync | **官方节点增量同步** |
| GET | /nodes/full | 官方节点全量 |
| GET | /rules/sync | **官方规则增量同步**（随 config_version） |
| GET | /user/rules | 获取云端自定义规则 |
| PUT | /user/rules | 上传/覆盖自定义规则（云备份） |

### 6.2 管理后台 API（需 admin 角色）

| 模块 | 路径 | 说明 |
|---|---|---|
| 用户 | /admin/users | 查询、封禁、改套餐、重置密码、延期 |
| 套餐 | /admin/plans | 增删改 |
| 节点分组 | /admin/node-groups | 增删改 |
| 节点 | /admin/nodes | 增删改、批量导入、排序、上下线 |
| 发布 | POST /admin/config/publish | 生成新版本并推送 |
| 发布 | GET /admin/config/versions | 历史版本 |
| 发布 | POST /admin/config/rollback/:version | 回滚 |
| 订单 | /admin/orders | 查询、手动开通 |
| 兑换码 | /admin/redeem | 批量生成、导出 |
| 规则 | /admin/routing-rules | 官方规则增删改、排序、锁定、分套餐 |
| 规则集 | /admin/rule-sets | 远程规则集管理 |
| 规则 | POST /admin/routing-rules/test | 输入域名/IP，返回命中规则（调试） |
| 设置 | /admin/settings | 注册开关、provider、公告等 |
| 日志 | /admin/audit-logs | 操作日志 |

### 6.3 注册开关逻辑

```
POST /auth/register
  → 读取 system_settings.allow_register
  → false：返回 403 { code: "REGISTER_CLOSED", message: "暂未开放注册" }
  → true ：继续校验（邮箱格式、验证码、IP 频率限制）
```

客户端启动时请求 `/app/config`，据此显示或隐藏注册入口。

---

## 7. 客户端设计

### 7.1 模块划分

```
lib/
├ core/
│  ├ singbox/        # libbox 封装、启动/停止、状态回调
│  ├ parser/         # 订阅与分享链接解析
│  ├ config_builder/ # 内部 Node → sing-box JSON
│  └ speedtest/      # 延迟测试
├ data/
│  ├ api/            # 后端接口
│  ├ db/             # 本地存储（节点、订阅、设置）
│  └ sync/           # 官方节点同步
├ features/
│  ├ auth/           # 登录注册
│  ├ home/           # 连接开关、当前节点
│  ├ nodes/          # 节点列表、测速、选择
│  ├ subscription/   # 自定义订阅管理
│  ├ plan/           # 套餐、VIP
│  └ settings/       # 分流、DNS、TUN、关于
└ main.dart
```

### 7.2 订阅解析器

支持输入类型：

| 类型 | 说明 |
|---|---|
| base64 订阅 | 每行一个分享链接 |
| Clash YAML | `proxies` 列表 |
| sing-box JSON | `outbounds` 列表 |
| 单节点链接 | `vless:// vmess:// trojan:// ss:// hysteria2:// tuic:// ...` |

统一内部模型 `Node { id, name, protocol, server, port, params{}, source }`，再由 config_builder 生成 sing-box outbound。

**自定义订阅功能：**
- 添加 / 编辑 / 删除 / 手动刷新 / 定时自动更新
- 显示订阅流量信息（解析 `subscription-userinfo` 响应头）
- 与官方节点在 UI 中分区显示
- 解析失败给出明确错误提示

### 7.3 官方节点同步

1. 本地保存 `local_version`
2. 调用 `/nodes/sync?since=local_version`
3. 校验签名 → 合并增量 → 写入本地加密存储
4. 当前连接节点被下线时，提示并自动切换
5. 离线时使用本地缓存

### 7.4 连接与分流（支持后台与软件内自定义规则）

**模式：** 规则 / 全局 / 直连

**规则来源与优先级（从高到低）：**

| 优先级 | 来源 | 说明 |
|---|---|---|
| 1 | 后台锁定规则（locked） | 如强制拦截、官方域名直连，用户不可覆盖 |
| 2 | 用户自定义规则 | 软件内添加，仅本机/账号生效 |
| 3 | 后台官方规则 | 后台编辑并发布，全体或按套餐下发 |
| 4 | 内置默认规则 | 局域网直连、国内 IP/域名直连 |
| 5 | final | 兜底：走代理 |

**支持的规则类型：** 域名（完整/后缀/关键字）、IP-CIDR、GeoIP、GeoSite、端口、应用包名（Android）、远程规则集。
**动作：** 代理 / 直连 / 拦截；代理时可指定节点组（如「游戏专线」）。

**后台规则：**
- 后台增删改规则或规则集，点「发布」后进入新的 `config_version`，客户端通过 `/rules/sync` 增量更新
- 可按套餐下发、可锁定、可排序，支持批量导入
- 提供「规则测试」工具：输入域名/IP，显示命中哪条规则，便于调试

**软件内自定义规则：**
- 规则页：添加 / 编辑 / 删除 / 启停 / 拖拽排序
- 快捷添加：在连接日志或访问记录中长按域名，选择「直连 / 代理 / 拦截」
- 批量添加：粘贴多行文本，每行一条（如 `domain-suffix,example.com,direct`）
- 导入 / 导出规则（JSON 或文本）
- 添加时检测冲突：与锁定规则冲突时提示「该规则被管理员锁定，无法覆盖」
- 本地存储为主，登录后可开启「云端同步」，跨设备共用

**合并生成配置流程：**
1. 拉取并校验官方规则（验签）
2. 读取用户自定义规则
3. 按上表优先级合并，去重，生成 sing-box `route.rules` 与 `rule_set`
4. 配置校验通过后再热更新/重启内核；失败则回退到上一份可用配置

**注意：**
- 用户规则数量设上限（如 500 条），避免性能问题
- 规则集下载走直连通道，并缓存本地，更新失败不影响现有规则
- 规则变更不应导致已连接的 VPN 断开，优先热重载

### 7.5 VIP 权限

- 套餐到期 → 后端不再下发 VIP 分组节点；客户端本地缓存也需按到期时间失效
- 过期后仅保留免费分组与用户自定义订阅

---

## 8. Web 管理后台

### 页面清单

1. **仪表盘**：用户数、活跃数、收入、节点状态
2. **用户管理**：列表、搜索、封禁、改套餐、延期、重置密码、设备管理
3. **套餐管理**：价格、时长、流量、设备数、可用节点分组
4. **节点管理**：
   - 分组管理
   - 节点增删改、拖拽排序
   - 批量导入（分享链接 / 订阅 / JSON）
   - 在线/离线/维护状态切换
   - **「发布」按钮**（生成版本并推送）
   - 历史版本与一键回滚
5. **订单管理**、**兑换码管理**
6. **分流规则管理**：
   - 官方规则增删改、拖拽排序、启停、锁定
   - 按套餐下发、批量导入（文本 / JSON）
   - 远程规则集管理（地址、格式、更新间隔）
   - 规则测试工具（输入域名/IP 查命中规则）
   - 随「发布」生成新版本，可回滚
7. **系统设置**：
   - 开放注册开关
   - 邮箱验证开关
   - 数据源模式（本地 / 面板）及面板 API 配置、连通性测试
   - 公告、维护模式、最低客户端版本
8. **操作日志**

---

## 9. 安全设计

| 项 | 措施 |
|---|---|
| 传输 | 全站 HTTPS，客户端可做证书固定 |
| 密码 | argon2 / bcrypt 加盐哈希 |
| 登录 | JWT 短期 + Refresh，登录失败限流，异常 IP 告警 |
| 节点数据 | 数据库加密存储；下发接口仅返回有权限节点 |
| 同步防篡改 | 节点响应带服务端签名，客户端用内置公钥校验 |
| 防滥用 | 注册 / 发码接口 IP 与邮箱频率限制，可加验证码 |
| 官方节点保护 | 客户端不提供官方节点明文导出；不将节点写入日志 |
| 设备限制 | 设备 ID 绑定，超限踢出最早设备 |
| 后台 | 管理员强密码 + 2FA，操作写入审计日志，后台可限制 IP 访问 |
| 版本控制 | `min_client_version` 强制更新 |

> 说明：客户端无法绝对防止节点被抓包提取，以上措施是提高门槛。

---

## 10. 开发路线

| 阶段 | 内容 | 产出 |
|---|---|---|
| P0 | 技术验证：Android 集成 libbox，手动配置节点能连通 | 能跑的 Demo |
| P1 | 后端：用户、认证、节点、分组、套餐、设置表与 API | 可用 API |
| P2 | 后台：登录、节点管理、发布与回滚、用户管理、注册开关 | 可用后台 |
| P3 | 客户端：登录注册、官方节点同步、连接、节点选择 | 内测版 |
| P4 | 订阅解析器 + 自定义订阅管理 | 订阅功能 |
| P5 | 分流规则（后台官方规则 + 软件内自定义）、DNS、测速、自动选择 | 完整体验 |
| P6 | VIP 套餐、订单、兑换码、设备限制 | 商业化 |
| P7 | 面板 API 适配层（PanelProvider）+ 后台切换 | 备用通道 |
| P8 | Windows / iOS 适配、安全加固、压测、上架 | 正式版 |

---

## 11. 给 AI 的提示词模板

### 通用前缀（每次都带上）

```
项目：Kernoq 多协议代理 App
内核：sing-box（libbox）
客户端：Flutter（Android 优先）
后端：<NestJS 或 Go>，数据库 PostgreSQL + Redis
后台前端：Vue3 + Element Plus
关键设计：官方固定节点由后台编辑并发布（config_version 增量同步）；
保留面板 API 适配层（NodeProvider 接口：LocalProvider / PanelProvider）；
后台可开关注册（system_settings.allow_register）。
当前进度：<已完成的模块 / 贴上相关代码>
```

### P1 后端

```
请基于以上设计，实现后端项目：
1. 项目结构与依赖
2. 数据库迁移脚本：users、plans、node_groups、nodes、config_versions、
   orders、redeem_codes、system_settings、devices、audit_logs
3. 认证模块：注册（受 allow_register 控制）、登录、刷新令牌、找回密码
4. 请完整给出文件内容，按文件分开输出。
```

### P2 节点发布

```
实现官方节点发布机制：
1. POST /admin/config/publish 生成新 config_version 并保存快照
2. GET /nodes/sync?since= 返回 added/updated/removed，按用户套餐分组过滤
3. 回滚接口
4. 响应使用 Ed25519 签名，给出客户端验签示例
```

### P3 客户端

```
实现 Flutter 客户端：
1. Android 通过 Platform Channel 集成 sing-box libbox，启动/停止 VPN
2. 登录注册页（根据 /app/config 决定是否显示注册）
3. 官方节点同步模块（增量同步、本地加密缓存、验签）
4. 节点列表页：官方节点 / 自定义订阅分区显示，延迟测试，选择节点
```

### P4 订阅解析

```
实现订阅解析器（Dart）：
输入：base64 订阅、Clash YAML、sing-box JSON、单节点链接
输出：统一 Node 模型，并生成 sing-box outbound JSON
覆盖协议：vless(reality)、vmess、trojan、ss、hysteria2、tuic、wireguard
请附单元测试和各协议的示例链接。
```

### P7 面板适配

```
实现 PanelProvider：对接 Xboard/V2Board API
接口：登录、用户信息、订阅链接获取
要求：实现 NodeProvider 接口，后台 system_settings.provider_mode 切换，
字段映射可配置，附连通性测试接口。
```

### P5 分流规则

```
实现分流规则体系：
1. 后端：routing_rules / rule_sets 表与管理接口，/rules/sync 增量同步，规则随 config_version 发布，支持 locked 与按套餐下发
2. 后台：规则管理页（排序、锁定、批量导入、规则测试工具）
3. 客户端：规则管理页（增删改、排序、批量粘贴、导入导出、冲突检测、云端同步）
4. 规则合并器：按 锁定 > 用户 > 官方 > 内置 > final 合并，生成 sing-box route.rules 与 rule_set，附单元测试
5. 配置校验失败时回退上一份可用配置
```

---

## 12. 注意事项

1. **合规**：面向不同地区提供或售卖代理服务，法律要求差异大，上架与运营前务必确认所在地及目标用户地区的法规。
2. **GPL**：sing-box 为 GPLv3，分发客户端需遵守其许可条款。
3. **iOS 上架**：VPN 类应用审核严格，需要企业或有资质的开发者账号，并提供隐私政策。
4. **支付**：套餐支付接入需符合各应用商店及支付渠道规则。
5. **备份**：数据库定期备份，config_versions 保留足够历史以便回滚。

---

*文档版本：v1.1（新增：后台与软件内自定义分流规则）*
