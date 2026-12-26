TG Hongbao 2.0 — 数据库设计文档
版本：V1.0
数据库：MySQL 8
字符集：utf8mb4
存储引擎：InnoDB
主键：BIGINT UNSIGNED，自增 ID
时间：数据库统一 UTC，展示时转换时区
1. 数据库设计原则
一个 Telegram User ID 对应一个系统用户。
所有 Bot 共用用户表和积分账户。
积分余额与积分流水必须一致。
红包创建、领取和退款必须使用事务。
邀请来源首次确认后不可覆盖。
工作人员和 Bot 使用独立关联表。
主要负责人和协助人员使用不同角色。
重要数据采用软删除或状态停用，不直接删除历史记录。
业务流水不允许直接修改。
所有关键操作支持幂等。
2. 用户系统
2.1 users

系统用户主表。

字段	类型	说明
id	BIGINT	主键
telegram_user_id	BIGINT	Telegram 用户 ID，唯一
username	VARCHAR(255)	Username
first_name	VARCHAR(255)	First Name
last_name	VARCHAR(255)	Last Name
language_code	VARCHAR(20)	语言
status	VARCHAR(30)	active/restricted/banned
first_seen_at	DATETIME	首次互动
last_active_at	DATETIME	最后活动
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间

索引：

UNIQUE(telegram_user_id)
INDEX(status)
INDEX(last_active_at)

用户不需要传统账号密码。

2.2 user_bot_interactions

记录用户与各个用户服务 Bot 的关系。

字段	类型	说明
id	BIGINT	主键
user_id	BIGINT	用户
bot_id	BIGINT	用户服务 Bot
first_started_at	DATETIME	首次启动
last_interacted_at	DATETIME	最后互动
start_count	INT	启动次数
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间

唯一约束：

UNIQUE(user_id, bot_id)

说明：用于统计用户在多个服务 Bot 中的使用情况，不代表邀请来源。

3. Bot 系统
3.1 telegram_bots

所有 Telegram Bot 统一存储。

字段	类型	说明
id	BIGINT	主键
telegram_bot_id	BIGINT	Telegram Bot ID，唯一
username	VARCHAR(255)	Bot Username
display_name	VARCHAR(255)	展示名称
bot_type	VARCHAR(30)	admin/service/group
token_encrypted	TEXT	加密 Token
webhook_secret_encrypted	TEXT	加密 Secret
webhook_url	VARCHAR(500)	Webhook URL
status	VARCHAR(30)	pending/active/disabled/error
last_update_at	DATETIME	最近收到 Update
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间

唯一约束：

UNIQUE(telegram_bot_id)

索引：

INDEX(bot_type, status)

Token 不允许明文返回到普通管理界面。

3.2 bot_assignments

Bot 与工作人员的分配关系。

字段	类型	说明
id	BIGINT	主键
bot_id	BIGINT	Bot
staff_id	BIGINT	工作人员
assignment_role	VARCHAR(30)	primary/assistant
status	VARCHAR(30)	active/inactive
assigned_by	BIGINT	分配管理员
assigned_at	DATETIME	分配时间
ended_at	DATETIME	结束时间
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间

约束：

同一 Bot 同一时间最多一个有效 primary。
同一 Bot 可以存在多个有效 assistant。
保留历史分配记录。
禁止通过删除历史记录改变历史业绩归属。
4. 工作人员系统
4.1 staff
字段	类型	说明
id	BIGINT	主键
telegram_user_id	BIGINT	Telegram ID，唯一
display_name	VARCHAR(255)	工作人员名称
status	VARCHAR(30)	active/disabled
activated_at	DATETIME	激活时间
created_by	BIGINT	创建管理员
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间

工作人员使用 Telegram ID 验证身份。

4.2 staff_performance

绩效统计汇总表。

字段	类型	说明
id	BIGINT	主键
staff_id	BIGINT	工作人员
bot_id	BIGINT	服务 Bot
period_type	VARCHAR(20)	day/week/month
period_start	DATE	周期开始
period_end	DATE	周期结束
new_users	INT	有效新增用户
active_users	INT	活跃用户
packet_participants	INT	红包参与用户数
packet_claims	INT	红包领取次数
calculated_at	DATETIME	计算时间
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间

唯一约束：

UNIQUE(staff_id, bot_id, period_type, period_start)

汇总数据必须能够根据原始记录重新计算。

5. 邀请系统
5.1 invitation_links

工作人员邀请链接。

字段	类型	说明
id	BIGINT	主键
staff_id	BIGINT	工作人员
bot_id	BIGINT	用户服务 Bot
invite_code	VARCHAR(100)	随机邀请代码
title	VARCHAR(255)	链接备注
status	VARCHAR(30)	active/disabled
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间

唯一约束：

UNIQUE(invite_code)

一个工作人员在同一个 Bot 可以有一条或多条链接，第一版默认创建一条主邀请链接。

5.2 invitation_attributions

用户首次邀请归属表。

字段	类型	说明
id	BIGINT	主键
user_id	BIGINT	用户，唯一
staff_id	BIGINT	原始邀请工作人员
bot_id	BIGINT	原始用户服务 Bot
invitation_link_id	BIGINT	邀请链接
attributed_at	DATETIME	首次归属时间
attribution_type	VARCHAR(30)	staff_invite/direct
created_at	DATETIME	创建时间

唯一约束：

UNIQUE(user_id)

重要规则：

用户首次有效归属只创建一次。
不允许后续覆盖。
没有有效邀请参数的用户可以记录 direct。
direct 记录也应锁定，防止后续人为改写。
无法确认来源的历史用户不能伪造邀请关系。
6. 群组系统
6.1 telegram_groups
字段	类型	说明
id	BIGINT	主键
telegram_chat_id	BIGINT	Telegram Chat ID，唯一
title	VARCHAR(255)	群组名称
chat_type	VARCHAR(30)	group/supergroup
status	VARCHAR(30)	active/disabled/error
linked_at	DATETIME	绑定时间
last_active_at	DATETIME	最近活动
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间
6.2 group_settings
字段	类型	说明
id	BIGINT	主键
group_id	BIGINT	群组
welcome_enabled	BOOLEAN	欢迎语开关
welcome_message	TEXT	欢迎语
packet_enabled	BOOLEAN	红包开关
min_packet_points	BIGINT	最小红包积分
max_packet_points	BIGINT	最大红包积分
min_packet_count	INT	最小份数
max_packet_count	INT	最大份数
default_expire_minutes	INT	默认有效时间
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间

群组规则只是初始配置，最终仍需通过业务层校验。

7. 积分系统
7.1 point_accounts

每个用户一个积分账户。

字段	类型	说明
id	BIGINT	主键
user_id	BIGINT	用户，唯一
available_points	BIGINT	可用积分
reserved_points	BIGINT	占用积分
total_earned	BIGINT	累计获得
total_spent	BIGINT	累计使用
status	VARCHAR(30)	active/frozen
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间

积分采用整数，不使用浮点数。

7.2 point_ledgers

积分账本。

字段	类型	说明
id	BIGINT	主键
transaction_no	VARCHAR(64)	业务流水号
user_id	BIGINT	用户
account_id	BIGINT	积分账户
entry_type	VARCHAR(30)	credit/debit/hold/release
points	BIGINT	积分数量
available_before	BIGINT	操作前可用
available_after	BIGINT	操作后可用
reserved_before	BIGINT	操作前占用
reserved_after	BIGINT	操作后占用
source_type	VARCHAR(50)	业务来源
source_id	BIGINT	关联业务 ID
idempotency_key	VARCHAR(100)	幂等键
description	VARCHAR(500)	说明
created_at	DATETIME	创建时间

约束：

UNIQUE(transaction_no)
UNIQUE(idempotency_key)
INDEX(user_id, created_at)
INDEX(source_type, source_id)

账本记录禁止更新或删除。

余额调整必须生成对应流水。

8. 红包系统
8.1 red_packets
字段	类型	说明
id	BIGINT	主键
packet_no	VARCHAR(64)	红包编号，唯一
creator_user_id	BIGINT	创建用户，可空
creator_type	VARCHAR(30)	user/admin/activity
bot_id	BIGINT	创建入口 Bot
group_id	BIGINT	发布群组
packet_type	VARCHAR(30)	random/fixed/welfare
total_points	BIGINT	总积分
reserved_points	BIGINT	当前剩余占用积分
packet_count	INT	总份数
claimed_count	INT	已领取份数
status	VARCHAR(30)	红包状态
message_id	BIGINT	Telegram 消息 ID
description	VARCHAR(500)	红包备注
expires_at	DATETIME	过期时间
completed_at	DATETIME	完成时间
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间

索引：

UNIQUE(packet_no)
INDEX(group_id, status)
INDEX(status, expires_at)
INDEX(creator_user_id, created_at)
8.2 red_packet_claims

红包领取记录。

字段	类型	说明
id	BIGINT	主键
packet_id	BIGINT	红包
user_id	BIGINT	领取用户
points	BIGINT	领取积分
group_id	BIGINT	领取群组
invitation_staff_id	BIGINT	原始邀请工作人员，可空
invitation_bot_id	BIGINT	原始邀请 Bot，可空
claimed_at	DATETIME	领取时间
created_at	DATETIME	创建时间

唯一约束：

UNIQUE(packet_id, user_id)

索引：

INDEX(user_id, claimed_at)
INDEX(invitation_staff_id, claimed_at)
INDEX(group_id, claimed_at)

邀请来源字段在领取时从永久归属记录复制，便于历史统计。

8.3 packet_refunds

红包退款记录。

字段	类型	说明
id	BIGINT	主键
packet_id	BIGINT	红包
creator_user_id	BIGINT	创建者
refund_points	BIGINT	退还积分
status	VARCHAR(30)	pending/completed/failed
idempotency_key	VARCHAR(100)	幂等键
completed_at	DATETIME	完成时间
created_at	DATETIME	创建时间

唯一约束：

UNIQUE(packet_id)

退款必须与积分账本保持一致。

9. 工作人员奖励
9.1 staff_rewards
字段	类型	说明
id	BIGINT	主键
staff_id	BIGINT	工作人员
period_start	DATE	统计开始
period_end	DATE	统计结束
reward_type	VARCHAR(50)	奖励类型
reward_description	TEXT	奖励说明
performance_snapshot	JSON	审批时绩效快照
status	VARCHAR(30)	pending/approved/rejected
reviewed_by	BIGINT	审核管理员
reviewed_at	DATETIME	审核时间
review_note	TEXT	审核意见
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间

本表只记录人工审核结果，不自动执行积分或现金支付。

10. 活动系统
10.1 activities
字段	类型	说明
id	BIGINT	主键
title	VARCHAR(255)	活动名称
description	TEXT	活动说明
status	VARCHAR(30)	draft/active/ended
starts_at	DATETIME	开始时间
ends_at	DATETIME	结束时间
rules	JSON	活动配置
created_by	BIGINT	创建管理员
created_at	DATETIME	创建时间
updated_at	DATETIME	更新时间
10.2 activity_participants
字段	类型	说明
id	BIGINT	主键
activity_id	BIGINT	活动
user_id	BIGINT	用户
joined_at	DATETIME	参与时间
result_data	JSON	参与结果
created_at	DATETIME	创建时间

唯一约束：

UNIQUE(activity_id, user_id)

活动奖励必须通过统一积分服务发放。

11. 系统及审计表
11.1 bot_updates

Telegram Update 幂等记录。

字段：

id
bot_id
telegram_update_id
update_type
status
processed_at
error_message
created_at

唯一约束：

UNIQUE(bot_id, telegram_update_id)
11.2 admin_users

Filament 后台管理员。

字段：

id
name
email
password
status
last_login_at
created_at
updated_at
11.3 admin_logs

管理员操作日志。

字段：

id
admin_user_id
action
target_type
target_id
before_data
after_data
ip_address
created_at
11.4 system_configs

系统配置。

字段：

id
config_key
config_value
config_type
description
updated_by
created_at
updated_at
11.5 bot_webhook_logs

Bot Webhook 运行日志。

字段：

id
bot_id
update_id
processing_status
duration_ms
error_code
created_at

不得记录 Bot Token、Webhook Secret 或不必要的用户隐私信息。

12. 推荐补充表

以下属于工程实现需要，建议一并创建：

bot_commands：Bot 命令配置。
bot_message_templates：Bot 消息模板。
group_bot_bindings：群组与 Bot 绑定。
staff_reward_reviews：奖励审批历史。
system_audit_events：关键业务审计事件。
queue_failures：任务失败记录（Laravel 默认失败任务表可替代）。
13. 核心数据库事务
创建红包
锁定创建者积分账户。
检查可用积分。
扣减可用积分。
增加占用积分。
创建积分流水。
创建红包记录。
提交事务。
异步发布 Telegram 消息。

消息发送失败不能导致积分凭空消失，必须进入可重试或退款流程。

领取红包
锁定红包记录。
检查状态和有效期。
检查领取次数。
检查是否重复领取。
计算本次积分。
扣减红包占用积分。
增加用户可用积分。
写入积分流水。
创建领取记录。
更新红包状态。
提交事务。

Telegram 消息编辑在事务提交后异步执行。

红包过期
锁定红包。
检查是否已经结束。
计算剩余积分。
将剩余积分退回创建者。
写入退款流水。
创建退款记录。
更新红包状态。
提交事务。

必须防止重复执行退款。

14. 数据一致性原则
积分余额不能小于零。
占用积分不能小于零。
已领取积分总和不能超过红包总积分。
已领取份数不能超过红包总份数。
红包剩余积分不能小于零。
同一用户同一红包最多领取一次。
同一用户只有一个首次邀请归属。
同一个 Bot 同一时间最多一个主要负责人。
工作人员绩效必须可以从原始业务记录重新计算。
15. 数据库版本管理

所有表必须通过 Laravel Migration 创建。

禁止直接在生产数据库手动创建未纳入 Migration 的业务表。

每次结构调整必须提交新的 Migration。
