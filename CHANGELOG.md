# Changelog

本文件记录用户可见的变化。未发布内容不代表已在公开下载或生产签名通道中可用。

## [Unreleased]

## [0.1.0-rc.3] - 2026-11-30

### Added

- 适配上游新 nightly 布局：模块集按发布实际资产动态识别，core/vanilla 必需，airline/assistant 可选，不再要求旧五模块齐全；未知 Folkways 资产不安装，未识别的已装 Folkways 命名 JAR 仍受保护。
- 配置页新增 Airline、Assistant 扩展开关。Airline 按审计目录补齐 Sable 2.0.6 与 Create 6.0.10；Assistant 所需 jpimini 已内嵌，无需额外前置。
- 发布的 `target_commitish` 为分支名时（如 v0.1.0 正式版记录 `master`），通过 release tag（含 annotated tag 逐层解析）固定唯一完整提交，再核对同提交成功发布 CI；release 渠道恢复可用。tag 无法解析为完整提交时拒绝。
- OpenList nightly 同步接受新四模块布局：core/vanilla 必需，其余已知模块按实际发布同步，公开目录读回数量随实际资产数。

### Changed

- 勾选了上游不再发布的模块（旧集成已并入 Core/Vanilla）时明确提示取消勾选；已托管的旧集成 JAR 在取消勾选后的下次安装时移除，不静默跳过。专服检查状态同样显示该提示，便于从配置文件纠正选择。
- 配置页与文档新增存档警告：Folkways 存档迁移后不可降级（当前上游数据版本 v5），回退只恢复 JAR，请先备份存档并在复制实例验证。
- 签名 manifest 通道保持旧五模块契约；其抓取/签名工具当前仅适用于仍发布旧布局的源，公共签名发布启用前需先现代化。

### Fixed

- 依赖表省略 `type` 时按 NeoForge 语义视为 `required`（真实 Sable 内嵌 Veil 即如此），不再误拒合法元数据；未知类型仍拒绝。
- 同一待安装更新按独立构建身份持久去重，重复检查、状态变化和重启不再重复提醒；状态页继续刷新。

- GitHub 校验 API 现在和附件一起遵守镜像优先、直连优先、地域提示与故障切换，不再将元数据固定为直连。
- 现有未托管 Folkways 可明确确认一次接管并更新；保留原包备份、官方包校验、模块范围、授权撤销和退出后替换。

- 切换 nightly 来源后立即安排最新选择的检查；检查忙碌期间仍可保存并接续，连续切换合并，旧来源结果不再覆盖新选择。
- 检查与结果明确显示实际仓库/频道，并为内嵌库覆盖校验、缺失发布 CI、下载中发行变化提供具体提示。

- 三个可选扩展在缺前置时可直接选择；按固定官方版本补齐主前置及间接依赖，一并验证、预下载和退出后安装。
- 已有兼容前置只读复用，不兼容或手动改动时保留原文件并提示；取消扩展不自动卸载前置。

- NeoForge Mods 配置按钮现有实际客户端界面，支持来源/频道、模块、网络、本地开发保护与保存后立即后台检查。
- 默认官方来源允许零 Folkways 首装，自动准备必需 LDLib2；主菜单可见预下载状态与暂无发行渠道。
- 保护开启期间仍可保存配置，合并保留最新高级字段；轮询读取保存后的设置。
- 本地开发按钮仅读取 `config.localDevelopment`，不再被 IDE/JVM/env/旧标记或 updater 身份自动开启。

### Changed

- 构建依赖升级为 Gradle 9.8.2、ModDev 2.0.148 与 JUnit 6.1.3；保持 Java 21 / NeoForge 1.21.1，Gson 仍采用 Minecraft 严格要求的 2.10.1。

- Windows 建连失败时只读回退到已启用的静态系统 HTTP 代理，不要求额外 JVM 参数；TLS、HTTP 状态、正文大小和摘要校验不绕过。

- 主安装流程改为一个 NeoForge Mod JAR，内嵌 helper 自动释放；不再要求用户手放 standalone、seed、元数据或密钥。
- 自身更新改为运行时检查/预下载、整个 JVM 退出后安装、下次启动加载，不承诺首次扫描前最新。
- 新配置的 `localDevelopment` 默认 false，已有配置保留原值；该开关仅暂停 Folkways 与依赖，自身更新改由独立 `selfUpdateEnabled` 控制。
- local=true 时自身检查、预下载、退出后安装和恢复继续；若要保留自己编译的 updater，需主动关闭自身更新。
- updater 同摘要改名可安全重绑定；字节不同的官方手动升级须验证官方摘要和 CI 后恢复托管，自身校验不可用不阻断 Folkways。
- 旧 Bootstrap/seed 方式及 6.1→7.1 验收作为历史兼容方式记录，不代替 drop-in 实测。
- 默认 Folkways 来源改为官方 GitHub Release，空实例可准备 Core、Vanilla 和缺失的 LDLib2；非空 `manifestUrl` 保留独立签名来源。

### Verification pending

- 扩展前置的发布验收须通过本次提交的两平台 CI；本地结果不替代公开发行身份验证。
- 客户端内网络升级、快速重开竞态与真实安装中断恢复仍需补充。
- Folkways 公共自动签名继续延期；默认官方 GitHub 来源使用平台资产摘要及对应 CI，不能称为数字签名。

### Current policy verification

- 真实隔离 NeoForge 客户端配置页验证旧 marker 不覆盖布尔开关、主动 local=true、独立自身检查与 Folkways 暂停；IDE 状态明确无已安装自身 JAR 目标，未验证自更新下载或退出后替换。
- 此前 28.1 的公开 CI 已通过：Windows Java 105 项通过；Linux 103 项通过、2 项平台专用跳过；两端 Python 64 项通过。国内镜像摘要与官方发布一致，本地开发下真实退出 helper 自更新通过。
- 实际退出 helper 在 local=true 下安装合成身份候选，自身更新与 Folkways 文件/队列隔离；采用预先验证的离线队列，不是公开网络更新。
- 隔离复制的官方 20.1 安装完成同摘要改名重绑定，local=true 时正式 HTTP 官方 API 自身检查成功；没有修改实际实例或替换 JAR。

### Previous local verification

以下为 2026-10-23 旧 policy 的结果；机器记录保持原始事实，旧 IDE 标记与本地模式阻止自身替换的行为不再作为当前契约。

- 正式 Java Transport 完成上游空实例真实网络预下载、独立 JVM 离线安装及官方 API 当前版本复查，三份 JAR 校验一致。

- 真实隔离客户端配置工厂、按钮保存、外部高级字段保留、本地保护、两页布局截图与返回通过。
- 首装三件套在真实隔离 NeoForge 21.1.233 专服加载、正常存档和退出通过；使用本地候选 updater，禁用网络下载。
- 本地 Java 96 通过/1 个测试卷能力跳过；Python 发布测试 55 通过，UI 验收源码编译通过且不进入公开 JAR。

- Windows 隔离 Java 进程完成公开单 JAR 14.1→14.2 的实际检查、预下载和退出后安装，摘要/归属/配置与有界缓存验证通过；该网络场景未启动 Minecraft。
- 两源真实 Core、Vanilla、LDLib2 与官方快照完成空集合首装、离线安装和当前版本复查；该场景为注入缓存互通，没有走 Java 正式 HTTP 或启动 Minecraft。
- 单 updater 的真实 NeoForge 专服完成正常存档、整 JVM 重启、原世界重开、限额拒绝保活与正常关闭；使用合成测试构建，未测试完整 Folkways 包、真实玩家或客户端。

## [0.1.0-rc.1] - 2026-10-23

### Added

- 独立 Java 21 Bootstrap 与 NeoForge 1.21.1 伴随 Mod。
- Folkways 两源、五渠道、同构建模块选择、游戏内周期提示与预下载。
- 默认本地开发保护、显式 JAR 接管、签名与摘要校验、受管安装恢复及有界缓存。
- GitHub 与允许镜像的故障切换，支持本地地域提示。
- OP 4 开发命令、正常停止、受监督专服重启及子进程门禁。
- 逐 JAR 离线签名发布、不可变版本归档、latest 指针和本地目录发布恢复。
- Windows/Linux CI 与官方更新器发布身份，固定 seed 的自身更新交接。

### Fixed

- 快速退出的子 JVM 不再因启动时间已不可读而误留启动门禁。
- Windows 8.3 与根目录别名可正常接管；受管目录内 symlink/junction 仍拒绝。
- GitHub 发布中断后通过授权分页发现同提交草稿，避免重复创建。

### Known limitations

- Folkways 公共自动签名通道与生产写入适配器尚未上线。
- 外链归档不保证上游删除后二进制仍存续。
- 完整客户端 `/restart`、任意启动器适配及断电耐久性尚未完成。
- seed 协议 v1 需手动安装，脚本不自动替换。
