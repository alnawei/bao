TG Hongbao 2.0 — Antigravity 开发实施计划
版本：V1.0
开发框架：Laravel 12
PHP：8.3
Telegram SDK：Nutgram
数据库：MySQL 8
缓存：Redis
管理后台：Filament
队列：Laravel Queue
开发方式：分阶段、模块化、测试驱动
1. 开发总原则

Antigravity 必须遵守以下规则：

先阅读 docs 目录中的所有产品文档。
不得擅自改变已经确认的业务规则。
不得一次性生成整个项目。
每个阶段完成后运行自动化测试。
不得虚构 Composer 依赖。
不得直接修改数据库生产数据。
不得覆盖未经检查的有效文件。
所有积分变化必须调用统一积分服务。
所有红包操作必须调用统一红包服务。
所有 Bot 共用统一业务逻辑。
每个 Bot 必须具有独立 Token 和 Webhook Secret。
所有敏感 Token 必须加密存储。
不允许在普通日志中记录敏感信息。
每个模块必须提供使用说明。
每个阶段结束后停止并等待人工确认。
2. 项目目录

目标目录：

tg-hongbao/

├── app/ │ ├── Console/ │ ├── Enums/ │ ├── Exceptions/ │ ├── Filament/ │ │ ├── Resources/ │ │ ├── Pages/ │ │ └── Widgets/ │ ├── Http/ │ │ ├── Controllers/ │ │ ├── Middleware/ │ │ └── Requests/ │ ├── Jobs/ │ ├── Models/ │ ├── Notifications/ │ ├── Policies/ │ ├── Services/ │ │ ├── User/ │ │ ├── Points/ │ │ ├── Packet/ │ │ ├── Bot/ │ │ ├── Staff/ │ │ ├── Invitation/ │ │ ├── Group/ │ │ ├── Activity/ │ │ └── Statistics/ │ ├── Telegram/ │ │ ├── Bots/ │ │ │ ├── Admin/ │ │ │ ├── Service/ │ │ │ └── Group/ │ │ ├── Commands/ │ │ ├── Callbacks/ │ │ ├── Middlewares/ │ │ ├── Keyboards/ │ │ └── Handlers/ │ └── Support/ │ ├── bootstrap/ ├── config/ ├── database/ │ ├── factories/ │ ├── migrations/ │ └── seeders/ ├── docs/ │ ├── PRD.md │ ├── DATABASE.md │ ├── BOT_FLOW.md │ └── DEVELOPMENT.md ├── resources/ │ ├── lang/ │ │ └── zh_CN/ │ └── views/ ├── routes/ ├── storage/ ├── tests/ │ ├── Feature/ │ ├── Unit/ │ └── Integration/ ├── .env.example ├── composer.json └── README.md

目录可以根据 Laravel 和 Nutgram 实际安装版本进行合理调整，但必须保持模块职责清晰。

3. 开发阶段
第一阶段：项目基础架构

目标：建立可以运行、测试和部署的 Laravel 项目。

任务：

创建 Laravel 12 项目。
配置 PHP 8.3。
配置 MySQL 8。
配置 Redis。
配置 Queue。
配置 Scheduler。
安装兼容版本的 Filament。
安装 Nutgram。
建立项目目录。
配置日志。
配置环境变量。
配置 PHPUnit 或 Pest。

交付：

可运行的 Laravel 项目。
Composer 依赖清单。
.env.example。
数据库连接。
Redis 连接。
基础测试。
README.md。

验收：

Laravel 正常启动。
数据库正常连接。
Redis 正常连接。
测试命令正常执行。
Filament 可以打开。

完成后停止，等待确认。

第二阶段：数据库与用户系统

任务：

创建 users。
创建 user_bot_interactions。
创建 telegram_bots。
创建 staff。
创建 bot_assignments。
创建 invitation_links。
创建 invitation_attributions。
创建 telegram_groups。
创建对应 Models。
创建 Eloquent Relationships。
创建 Enums。
编写数据库测试。

验收：

Migration 可以完整执行。
用户 Telegram ID 唯一。
用户跨 Bot 不会重复创建。
Bot 与工作人员关联正确。
邀请来源可以正确建立。
历史邀请归属不会被覆盖。

完成后停止，等待确认。

第三阶段：积分系统

任务：

PointAccount 模型。
PointLedger 模型。
PointService。
积分账户初始化。
积分增加。
积分扣减。
积分占用。
积分释放。
积分流水查询。
账户冻结。
幂等控制。
并发测试。

验收：

不允许负积分。
不允许直接修改积分余额。
每次变化都有流水。
重复请求不会重复加分。
并发扣减不会超出余额。
积分账户和账本可以核对。

这是整个系统最重要的模块之一，必须优先完成。

完成后停止，等待确认。

第四阶段：红包系统

任务：

RedPacket 模型。
RedPacketClaim 模型。
PacketRefund 模型。
PacketService。
普通随机红包。
固定积分红包。
福利红包。
红包创建。
红包领取。
红包结束。
红包过期。
积分退还。
红包统计。
并发领取测试。

验收：

红包总积分正确。
已领取积分不会超过总积分。
已领取份数不会超过总份数。
同一个用户不能重复领取。
并发领取不能超发。
红包过期不会重复退款。
Telegram 消息失败不会造成积分丢失。

完成后停止，等待确认。

第五阶段：多 Bot 核心架构

任务：

BotRegistry。
Admin Bot。
Service Bot 动态注册。
Group Interaction Bot。
Bot Token 加密。
Webhook Secret 管理。
多 Bot Webhook 路由。
Bot 身份验证。
Bot 启停管理。
Bot 运行状态。
Bot Update 幂等处理。
Bot 故障日志。

要求：

所有 Bot 通过统一的业务 Service 操作数据库。

不能因为增加一个服务 Bot 就复制一套用户、积分或红包业务代码。

验收：

管理 Bot 正常工作。
至少两个用户服务 Bot 可以同时工作。
群互动 Bot 可以独立工作。
所有 Bot 使用统一用户数据。
不同 Bot 的 Token 互相隔离。
Bot 发生故障不影响其他 Bot。

完成后停止，等待确认。

第六阶段：工作人员和邀请系统

任务：

工作人员创建。
Telegram 身份验证。
主要负责人分配。
协助人员分配。
工作人员权限控制。
邀请链接创建。
邀请链接绑定 Bot。
邀请来源归属。
首次邀请归属锁定。
跨 Bot 用户识别。
邀请用户红包参与统计。
工作人员绩效统计。

验收：

每个 Bot 同时只有一个主要负责人。
可以配置多个协助人员。
工作人员只能查看授权 Bot。
邀请链接能够正确识别工作人员。
用户首次有效邀请来源不可覆盖。
群红包参与可以关联原始邀请工作人员。
工作人员统计可以按周期查询。

完成后停止，等待确认。

第七阶段：三个 Bot 的交互功能

任务：

Admin Bot
管理员验证。
Bot 管理菜单。
新增 Bot。
Bot Token 验证。
工作人员管理。
Bot 分配。
运营统计。
奖励审批。
User Service Bot
/start。
用户自动识别。
个人中心。
积分查询。
积分流水。
红包记录。
邀请入口。
帮助中心。
Group Interaction Bot
群组自动识别。
群组绑定。
红包发布。
红包领取。
红包进度。
群组公告。
群组权限检查。

验收：

三个 Bot 的业务流程都能够真实运行。

完成后停止，等待确认。

第八阶段：Filament 管理后台

任务：

管理员登录。
仪表盘。
用户管理。
积分管理。
红包管理。
Bot 管理。
工作人员管理。
邀请管理。
群组管理。
奖励管理。
活动管理。
权限管理。
操作日志。
系统设置。

要求：

中文界面。
表格支持搜索。
支持分页。
支持条件筛选。
重要操作二次确认。
权限按角色隔离。
积分修改必须填写原因。
敏感 Token 不允许明文展示。

完成后停止，等待确认。

第九阶段：统计与运营

任务：

新增用户统计。
活跃用户统计。
邀请来源统计。
Bot 运营统计。
群组统计。
红包统计。
积分统计。
工作人员绩效统计。
奖励人工审核。
统计数据导出。

所有统计应能够追溯原始业务记录。

完成后停止，等待确认。

第十阶段：安全、测试和部署

任务：

全面运行自动化测试。
积分并发测试。
红包并发测试。
多 Bot 隔离测试。
Webhook 安全测试。
工作人员权限测试。
邀请归属测试。
数据备份测试。
队列失败恢复测试。
日志脱敏检查。
Nginx 配置。
HTTPS 配置。
Supervisor 或 Systemd 进程管理。
正式环境部署。

验收：

关键业务测试全部通过。
不存在已知积分账本不一致问题。
多 Bot 可以同时运行。
失败任务可以追踪和恢复。
数据库备份可以恢复。
敏感凭证没有泄露。

完成后交付部署说明和测试报告。

4. 核心自动化测试要求
用户测试
首次用户自动创建。
重复用户不重复创建。
不同 Bot 识别同一用户。
用户资料更新。
积分测试
积分增加。
积分扣减。
积分占用。
积分释放。
重复请求。
并发扣减。
账户冻结。
红包测试
创建普通红包。
创建固定红包。
领取红包。
重复领取。
并发领取。
红包过期。
红包退款。
Telegram 消息发布失败。
邀请测试
有效邀请链接。
无效邀请链接。
用户首次归属。
多 Bot 重复进入。
更换服务 Bot。
已有邀请来源不可覆盖。
群红包参与关联邀请工作人员。
Bot 测试
Bot Token 验证。
Webhook 验证。
多 Bot 并发 Update。
Bot 停用。
Bot 恢复。
不同 Bot 权限隔离。
工作人员测试
主要负责人分配。
协助人员分配。
工作人员停用。
负责人转移。
绩效统计。
奖励审批权限。
5. Antigravity 每阶段工作汇报格式

每个阶段结束后必须输出：

1. 完成情况
已完成模块。
未完成模块。
遗留问题。
2. 文件变更

列出新增、修改和删除的所有文件。

3. 数据库变更

列出 Migration 和字段变更。

4. 测试结果
测试总数。
通过数量。
失败数量。
未覆盖项目。
5. 运行方式

提供真实可执行的命令。

6. 风险

说明当前发现的问题。

7. 下一阶段

只提出下一阶段任务，不自动开始。

6. Antigravity 首次启动指令

开始开发之前，先读取：

docs/PRD.md
docs/DATABASE.md
docs/BOT_FLOW.md
docs/DEVELOPMENT.md

理解整个项目架构。

不要立即生成全部业务代码。

先检查项目目录、PHP 版本、Composer、MySQL、Redis 和当前 Laravel 环境。

如果项目不存在，准备创建 Laravel 12 项目。

如果项目已经存在，先分析现有代码，不得直接覆盖。

然后只执行第一阶段：

项目基础架构。

完成后运行测试，输出工作汇报并停止，等待人工确认。

禁止跳过阶段。

禁止擅自修改产品需求。

禁止实现本项目明确排除的博彩、现金下注、赔付和充值提现业务。
