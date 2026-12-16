# 站点更新日志

本站（`my-software-hub` 门户）自身的变更史。**不是产品更新日志**——产品日志在 `products/<id>/changelog.md`，跟着产品发版走。

- 类型与本仓提交规范同源：`feat` 新增能力 / `fix` 修错 / `refactor!` 破坏性改动 / `chore` 工程杂项 / `docs` 文档与方案。
- 一行 = 一个提交批次里的一件事，句子和 commit message 一致，不另写一套说法。
- 行尾短哈希可 `git show <哈希>` 复核；最新一节没有哈希，因为它就是当前 HEAD 这批。
- 根目录 md 不在发布白名单内（`config.mts` 只放 `index.md` 与 `products/**`），本文件不上线、不需要登记。

## 2026-12-16

- docs(table-flow): 增加真实网站采集与调试报告标注截图，补齐手动选表、快照核对和 JSON 反馈步骤，同步使用指南镜像。

- docs(table-flow): 更新 v2.1.3 下载快照和更新说明，为安装、采集导出、翻页恢复、网页填充、激活与开发者反馈补充操作配图，同步使用指南镜像、内容包和一致性夹具。

## 2026-12-12

- docs(table-flow): 同步 v2.1.2 虚拟滚动保护读取与离线页在线设备码说明，更新功能、范围、价格、FAQ、排查和用户更新日志。
- feat(content): 跟随发布仓 TableFlow v2.1.2 更新下载快照与客户端更新文案，重生成内容包和一致性夹具。

## 2026-12-09

- docs(table-flow): 同步加密离线申请、TFOL 文件导入与按次/时长授权，修正断网和重装后的免费额度说明。
- docs(content): 同步使用指南、隐私政策和设备披露三份镜像及哈希，更新 TableFlow 内容包与一致性夹具。

## 2026-11-24

- docs(table-flow): 按 2.1.0 同步逐页确认、续费核验与手动采集状态，更新三份镜像与内容包
- fix(content): 构建前先同步发布清单，修复站点下载版本停留在 2.0.3

## 2026-11-23

- docs(table-flow): 同步 2.1.0 逐页确认、同批切换和恢复操作，更新三份镜像与内容校验。

- docs(table-flow): 同步手动翻页后「确认填充本页」与漏捕动作重新核对步骤，更新指南镜像、登记哈希、功能页和快速上手。

## 2026-11-22

- docs(table-flow): 同步网页填充反馈、运行中模式切换、后续翻页段与单步操作，以及余额和自动申领核对披露三份镜像。

- docs(table-flow): 同步手动点击下一页立即显示采集中提示、保存完成后解锁的操作说明。

- docs(table-flow): 补充网页已翻页、执行授权到期时的续采步骤。

- docs(table-flow): 更新手动转自动的点击、回车和交接状态说明。

- docs(table-flow): 同步自动手动模式切换的同页核对与在途页保存步骤，更新使用指南镜像及双向SHA-256。

- docs(table-flow): 采集阶段文案改为准备采集，说明首次启动与正常连续采集的授权行为，同步使用指南镜像和登记哈希。

- docs(table-flow): 移除当前续费通知教程与权限承诺，保留账户和实际使用时的在线续费核验，补齐手动采集的权限、翻页、加载核对、读取、保存与静态等页说明。
- docs(content): 先同步结构化文案真源，再生成 TableFlow 内容包及一致性夹具，逐字同步三份镜像与双向 SHA-256；保留历史版本、部署记录及发布缓存。

## 2026-11-21

- docs(table-flow): 同步自动与手动实际读页共用采集中反馈、保存后等待翻页解锁的说明，更新使用指南逐字镜像及双向 SHA-256。

- docs(table-flow): 使用指南同步手动采集启动和处理时的持续加载动画、正常等页状态与错误恢复，更新逐字镜像及双向SHA。

- docs(table-flow): 正式功能口径补齐在线续费核验、可选通知启停与撤权、统计响应优化及失败恢复步骤，校准过期旧码与离线授权边界；同步功能页、价格、FAQ、排查、快速上手与功能导读。
- docs(content): 更新 TableFlow 结构化内容源并生成内容包及一致性夹具，逐字同步使用指南与双向 SHA-256；价格和下载版本清单保持不变。

- docs(table-flow): 同步在线续费权威核验、用户主动开启的可选通知及订阅隐私披露三份逐字镜像，登记双向 SHA-256；保留发布版本缓存。

## 2026-11-20

- docs(table-flow): 按当前源码校准「翻页模式」、自动段后续页数、手动等待与继续结束入口，补齐当前任务和历史任务的清理步骤、恢复绑定及 Debug 能力边界。
- docs(table-flow): 更新功能导读中的开始扣费与不退款规则，保持订阅页人工购买、后台续费及赠额审批口径，保留历史发布记录和现有下载清单。
- docs(content): 按开发仓逐字同步三份镜像并登记当日双向 SHA-256，先更新结构化真源，再生成 TableFlow 内容包、不可变 revision 与一致性夹具。

## 2026-11-19

- docs(table-flow): 同步免费采集确认开始扣1次、失败和零结果等不退还、同任务继续切换及重复输出不重扣，移除首次交付样例闸门与固定赠送承诺，旧预留任务仅保留兼容说明。
- docs(table-flow): 更新同一模式行切换、中央弹窗确认即执行、取消后原模式暂停与自动段完成后重填次数；Pro 沿用微信/支付宝人工激活，续费和额外额度后台处理，赠额仅复核原未到账机会，补充离线付费与 Debug 手动启用边界。
- docs(content): 逐字同步使用指南、隐私政策和设备披露三份镜像及 SHA-256，更新结构化短文案、生成包与一致性夹具；价格、授予配置和发布版本缓存不变，保留历史日志。

- docs(table-flow): 同步采集状态栏自动/手动切换、后续次数确认和取消后继续操作，更新使用指南镜像与哈希。

- docs(table-flow): 同步额度服务升级维护时保留数据与原请求的使用指南说明，更新逐字镜像与哈希。

## 2026-11-18

- docs(table-flow): 同步使用指南中的「获取完整结果（行数）」入口与首次交付确认步骤，更新逐字镜像哈希。

- docs(table-flow): 统一官网正式功能说明与完整操作教程，补齐翻页预留、首次完整交付一次结算、自动手动切换、五分钟预留、跨标签和重启恢复、原请求核对与本地清理，区分网页填充开始扣费。
- docs(content): 同步 TableFlow 结构化内容、生成包与一致性夹具；完善正文和逐字镜像分工、哈希登记、生成校验顺序与固定快照构建说明，历史发布记录保留原文。

- docs(table-flow): 按当前扩展界面更新九类设置/页内标签、默认账户与订阅入口、独立手动翻页按钮；更新快速上手、FAQ、排查、购买续费与压缩包更新路径，补拍设置/填充策略/隐私诊断截图。
- docs(table-flow): 同步强恢复与重复赠额人工复核说明，更新使用指南、隐私政策和设备披露三份逐字镜像及哈希；保留渠道版本事实，不部署站点或在线服务。

## 2026-11-15

- docs(table-flow): 同步 v2.0.4 本地候选的使用/隐私/设备披露镜像与 SHA，补齐在线取码、续租和停止恢复超时帮助；保留已发布版本事实，未部署或发布站点。

- docs(table-flow): 同步联网请求超时设置与超时重试引导，更新使用指南镜像、FAQ和排查说明，保留开发态标记。
- docs(table-flow): 同步手动翻页采集/填充、虚拟页身份与结构保护、新版设置导航；明确标记开发态能力尚未发布，逐字镜像使用指南并更新哈希。内容包经工具重新生成，线上版本缓存与其他产品不变。

## 2026-11-11

- docs(table-flow): 同步当前使用指南、隐私政策与设备特征独立披露，校正强凭据恢复、浏览器下限、本地诊断与网页填充边界，并补 Chrome 增强型安全浏览信任提示说明；更新结构化内容与镜像登记。

## 2026-10-26

- feat(table-flow): 新增「排查手册」页——按现象组织的问题定位文档（采集与导出 / Excel 填充网页 / 激活额度 / 开发者反馈），5 张真实运行截图，`data/products.json` 的 sections 登记到「常见问题」之前
- docs(products): 排查手册扩充采集与填充两节至 38 条——列名错乱、科学计数法精度、重复行、只采到当前页、合并样式丢失、采集中断；导入失败、起始行列错位、`不填充`/`未选择` 区分、只读与不支持控件、页面自动提交、部分失败、填充变慢、模板跨设备；开发者反馈改为五步（已知边界 → 调试控制台 → 对应页签 → 导出报告 → 邮件模板），补「什么样的问题描述最有效」对照
- docs(products): 排查手册的「开发者反馈」改为用户视角——删去「看哪个页签」这类开发者操作说明，新增关键一步「把出问题的操作完整重做一遍再立刻导出」并说明理由（记录只在内存、刷新或关闭即清零），补第五步「截图提示语」与「为什么必须要那份 JSON」
- chore(site): 联系邮箱更名 `2764574625@qq.com`（`data/site.json` 与 TableFlow 隐私政策镜像同步，`data/mirrors.json` 哈希与 syncedAt 更新）

## 2026-10-24

- chore(aoci): 接入 AOCI 仓库认知——`aoci init` 生成 AGENTS 合同、LF 行尾属性与 `.aoci` 治理配置（目录内默认全忽略，白名单只放行 baseline/config/curation 等正式资产）
- chore(aoci): `aoci scan` 建立 164 文件字节级基线（node_modules 等 6283 个文件排除在外）
- feat(aoci): 首建全仓认知索引 `aoci.txt`/`aoci.meta.txt`/`aoci.code.txt`——161 条 Entry 覆盖主题组件、根文档、五产品内容源与页面、schema 契约、19 个脚本与图标/二维码资产，收尾 Verify/Check/Guide 全绿（aligned）

## 2026-10-23

- docs(products): TableFlow 设置页搜索与悬浮图标恢复口径跟进主仓 `42017f9`/`61ff335`——`usage-guide.md` 镜像再前进（图标隐藏后点扩展图标恢复并开面板、图标还在时点图标只重扫不开面板、设置页搜索与快捷键）；`features.md` 新增「设置页搜索」行并改写 FAB 行为；`scope.md` 补设置页搜索能力行；`faq.md` 新增「悬浮图标不见了」「设置项太多」两问；`changelog.md` v2.0.2 段补设置页搜索小节与「×」定位修复
- docs(products): TableFlow v2.0.2 上线前文案全量同步——`usage-guide.md` 镜像跟上主仓 `d03197d`（悬浮图标收起/隐藏、设置滑块、场景识别与异常值、中文单位、合并单元格去重、行内脚注）；`scope.md` 框架矩阵补 vxe-table / TDesign / Arco 与 div 型行网格、虚拟表改为保留样式与合并、跨域帧内可手动拾取翻页入口、统计缓存 32MB 上限与六项检测；`features.md` 补方块表适配、固定列表头分离、行内脚注开关、悬浮图标与滑块交互、统计检测全接入；`pricing.md` / `faq.md` / `overview.md` 框架清单与统计口径跟进；`changelog.md` 新增 v2.0.2 官方说明对照行与用户视角详细条目（账号锚、权限收敛、悬浮图标、统计检测、方块表适配、嵌套三层、假阴性标记）

## 2026-10-22

- docs(products): TableFlow 隐私政策跟上主仓 v2.0.2——`privacy.md` 镜像前进到「恢复账号标识哈希披露」版（设备注册读取已登录 Chrome / Edge 账号的 id 或邮箱，仅本地哈希，服务端只存加盐二次哈希、默认保留 180 天），适用版本改 v2.0.2；`usage-guide.md` 同步主仓「收紧用户可见文案」；安装页权限说明改写为账号 id 优先、覆盖 Edge MSA / Entra ID；镜像登记 `pendingRelease` 记 2.0.2（线上 `update.json` 仍为 2.0.1，v2.0.2 尚未正式上线）

## 2026-10-19

- feat(content): TableFlow 版本事实推进到 2.0.1——`releases.json` 由 2.0.0 前进到 2.0.1，直链改 `table-flow-v2.0.1.zip`，notes 用发布脚本 `--notes` 原文；重新生成内容包（`version.current` 与下载直链随之解析到 2.0.1，新增不可变 revision `content-072f632e4182`）并同步重生成 13 份夹具
- feat(products): TableFlow 更新日志把 v2.0.1 并入官方更新说明对照表（列为当前版本，发布日 2026-10-19），条目头去掉「待发布」并改为指向官方说明的工程口径；v2.0.0 行降为非当前版本
- chore(sync): `releases.json` 的 table-flow `notes` 换回线上 `update.json` 原文——构建时拉取发现快照里存的仍是手写摘要（版本号与直链没变，`notes` 也不参与渲染），顺手对齐，避免工作树长期挂着一笔假漂移
- feat(content): 内容源 `update.*` 文案切到 v2.0.1——badge/summary/text/detail 换成统一接入链、横向虚拟列与 iframe 重载修复口径；重生成 table-flow 内容包（新增 revision `content-70db657ee7f2`）与 13 份夹具；版本事实仍留 v2.0.0，等 2.0.1 包上线后再 `pnpm sync` 推进
- docs(products): TableFlow 文档跟进主仓 v2.0.1 口径——usage-guide 镜像的当前版本行与 privacy 适用版本改为 v2.0.1（新增「统一表格接入架构 + 调试控制台 Grid 画像」），登记哈希与 `pendingRelease` 记 2.0.1；changelog 补 v2.0.1 待发布条目，features 加「统一表格接入」行并把调试台写成八页签，scope 补 LBI div 网格适配、横向虚拟列投影修复与 Grid 页签排障指向，faq 新增「div 网格为什么没被识别」一问
- chore(sync): TableFlow 两份逐字镜像跟上主仓 v2.0.0——usage-guide 前进到「选择表格 / 设置填充行列 / 检查映射 / 批量填充」四步改版版（含「行 × 列」区域自动识别、None 映射、前 10 行 × 前 10 列对照表、填完一轮回第 1 行、免费次数 3 → 5），privacy 适用版本改为 v2.0.0；登记表哈希与同步日更新为 2026-10-19，`pendingRelease` 记 2.0.0
- feat(products): Excel 填充网页改为免费分档——单页批量填写免费（自动翻页与采集共享同一份免费额度），网页填充模板仍为 Pro；features / scope / pricing / quickstart / overview 五页同步新四步、区域选择、对照表与「只有显式开启才点分页入口」的边界
- feat(content): 登记 `limits.freePaging.flows` 承重事实——默认授予的采集流程次数不再是 md 里的裸数字，改为内容源单点维护（生效版本 2.0.0），pricing 与 faq 改用 `<Fact>` 取值；内容源 `update.*` 文案切到 v2.0.0 口径
- feat(products): TableFlow 更新日志补 v2.0.0 条目并并入官方更新说明对照表（列为当前版本），覆盖 Excel 填充网页、表格统计 v2、免费额度跨卸载重装保持、默认授予次数调整与两项导入/填充修复；新增「Excel 填充网页要 Pro 吗」FAQ

## 2026-10-17

- docs(products): TableFlow 网页填充口径跟上主仓 `5f15788`——usage-guide 镜像逐字前进到「行/列/单元格范围选择 + 填充模板 + 控件适配器」版并重算登记哈希（`pendingRelease` 1.7.0 保持）；features 页四步闭环、下拉严格匹配、填充模板、撤销上次填充与设置项名（默认值→偏好）同步新口径；scope 页两处边界行改写为「真实表格行或普通表单 + open Shadow DOM / 同源 iframe 组合」
- feat(products): 安装页 Edge 行补 Edge Add-ons 商店页面链接（iedocnmbkmhoeccfdoilabeffkncbhmn，已核对开发者 pikachuprogrammer01 与线上 v1.6.1 一致）；快速上手页「面板里的四步」改为采集工作流口径并补面板头部入口（模式切换 Excel 填充网页 / 统计 / 调试），一次完整导出流程同步批量勾选、虚拟列表补全、页数预算与统计入口
- feat(products): TableFlow 获取通道改为三条——Chrome 已上架 Chrome Web Store（商店页面链接进安装页），安装/更新/对比三页口径同步：Chrome 用户首选商店自动更新，压缩包降级为 360 极速等其余 Chromium 内核浏览器通道；usage-guide 镜像随主仓「Edge 商店与 Chrome 应用商店用户由浏览器自动更新」表述重新同步并更新登记哈希
- chore(sync): TableFlow 文档面整体跟上主仓——usage-guide.md 逐字镜像前进到「表格统计 + Excel 填充网页（Pro）+ 批量导出」版并更新镜像登记哈希（同步日 2026-10-17，pendingRelease 记 1.7.0）
- feat(products): TableFlow 功能全景/适用范围/免费与 Pro/常见问题/安装五页同步新能力口径——表格统计（免费 15 项指标）、Excel 填充网页（Pro）、批量当前页采集导出（Pro）、Markdown 导出、脚注标记剥离、自定义导出文件名、ul/li 列表表格、加载更多 append 采集；翻页页数改为自起始页起算的预算口径
- feat(products): TableFlow 免费额度口径改为「平台真值」——默认 3 次授予、耗尽后预算内自动核对、平台重置/追加后自动恢复、卸载重装不刷新；离线授权到期转免费需联网补进定价与 FAQ
- feat(products): 安装页权限清单补 `identity` / `identity.email` 与授权服务器定点主机权限（不申请 cookies 权限）；产品首页与快速上手补统计与网页填充入口、对比表导出格式加 Markdown
- refactor(theme): 直链下载按钮统一为「免费下载 latest」——不再把快照版本号打印在按钮上，同时去掉按钮下方的更新摘要与「该版本自 X 起未变化」快照日期两行；`DOWNLOADS.md` 的 Hero 文案模板同步，并修掉模板行尾多出的右括号
- feat(theme): 全站不再显示版本号——移除目录卡片与产品落地页的 `v1.6.1` 徽章、`<ReleaseInfo>` 的「当前版本 vX」、两个下载面板标题里的版本号（改「下载最新版」），auto-clicker 概览与 FAQ 里两处 `<Fact id="version.current">` 改写为不标版本的说法；下载文件名与直链 href 仍带版本号（那是下载物的真名，不能省）
- feat(content): TableFlow 版本号改为构建期从线上清单注入——`packageFromSource` 读 `.vitepress/release.json`（`update.json` 快照）写入 `version.current`，内容源里删掉该条字面量，`validateSource` 拒绝再把它写回源里；发新版只需改 `update.json`，站点仓零改动。快照是拉取失败占位 `0.0.0` 时不注入
- fix(content): 内容包 hash 不再受键书写顺序影响——`payloadHash` 递归排序对象键，此前挪动一条 fact 的位置就会算出新 revision、让历史里凭空多一份同内容包；顺带补 5 条注入用例，`test-content.mjs` 44 → 49
- feat(content): 版本号注入扩到所有接了发布仓的产品——`sync-release.mjs` 从单产品 `.vitepress/release.json` 改为多产品 `.vitepress/releases.json`，按 `releaseBranch` 各拉一份清单；WPS Enhancer 与 Auto Clicker 的内容源删掉写死的 `version.current`，下载地址改为 `{version}` 模板由构建期填充（WPS 的 Gitee/GitHub 下载源、Auto Clicker 的 Gitee/GitHub zip base 都不再手拼版本号）；`validateSource` 对这类产品同时拒绝写死的版本号与写死的下载地址
- feat(data): Auto Clicker 登记 `releaseBranch: auto-clicker-mac`——它本来就有 `my-software-releases` 的 update.json 清单，只是没接上，版本号才一直是源里手写的；接上后进入发布 dry-run 链路
- fix(theme): Auto Clicker 下载面板不再列出带版本号的文件名（`Auto-Clicker-v1.1.0-arm64.zip`），只留平台与来源；`products/table-flow/changelog.md` 去掉手写的「**当前最新版**」标注，改为指向安装页按钮，日志标题只保留发布日期
- 站点不再有任何手写的版本号：`README.md`、`DOWNLOADS.md`、`CLIENT-INTEGRATION.md` 的口径同步为「版本号由拉取清单注入、页面不显示、源里禁止写死」

## 2026-10-16

- chore(sync): privacy.md 镜像跟上主源 eff78be 之后的合并版——开发仓在政策里补了「离线授权到期后本机按免费用户处理、免费翻页需联网」一句，登记表哈希与同步日更新为 2026-10-16

## 2026-10-15

- feat(products): TableFlow 隐私政策同步设备特征采集披露——安装时上传的 6 项设备特征、屏幕分辨率与 WebGL 渲染器改由固定采集页读取、用途限定与保留期限，并补上 1.6.1 已申请却从未披露的 `identity` / `identity.email` 权限说明；按「只说明采集什么、不用于其他用途」的口径不写服务端 Cookie 机制
- chore(sync): 镜像登记表 `data/mirrors.json` 的 privacy.md 哈希与同步日更新为 2026-10-15（主源 `table-flow/docs/PRIVACY_POLICY.md` 同批改写，逐字节一致）

## 2026-10-10

- feat(theme): 新增全局样式层 `custom.css`，统一品牌色、正文字号、焦点态与产品落地页的宽画布版式
- feat(site): 站点文案与导航改为作品集口径——导航拆成「所有作品 / 精选项目 / 其他产品 / GitHub ↗」，首页文案集中到 `data/site.json` 的 `home` 键
- feat(theme): 首页 Hero 与作品目录重构为作品集布局，沿用产品真实图标与内容包，补移动端断点
- feat(products): 产品首页改为独立落地页（`pageClass: product-landing-page`），去掉手写目录链接，改由 `<ProductOverview/>` 承载
- chore(sync): 同步 TableFlow 发布说明为「发布两步化验证」
- fix(theme): 自定义样式层改为在默认主题之后引入——两者变量同权重，排在前面会被 VitePress 的 `:root`/`.dark` 覆盖，整层配色从未生效

## 2026-10-07

- fix(auto-clicker): 下载直链改指发布仓的 Gitee 版本 tag 与 GitHub release，本站不再托管安装包（删掉 `public/assets/auto-clicker-mac/v1.1.0/` 两个 zip）
- feat(lint): `public/` 里出现安装包即 lint 红——站点只挂直链，二进制归发布仓
- feat(guard): 新增 `scripts/changelog-guard.mjs`，动了发布面却没记本日志就让 `pnpm validate` 红
- fix(sync): 版本事实没变时不重写 `.vitepress/release.json`（每次构建刷 `fetchedAt` 会让工作树永远脏），页面文案随之改为"该版本自 X 起未变化"
- fix(scripts): `sync-release.mjs` 的 CLI 入口判定要过 realpath——macOS 上 `/var`、`/tmp` 是软链，只比字符串会让 `pnpm sync` 静默空转
- feat(deploy): 旧地址 301 到新路由（`public/_redirects`，11 条），`/overview` 这类历史链接不再 404
- feat(site): 每一页底部挂出联系邮箱与用途说明，文案与邮箱只在 `data/site.json` 的 `contact` 键存一份
- refactor(theme): 底部区块走 `layout-bottom` 插槽——VitePress 自带页脚在带侧栏的产品页会被隐藏，塞进 `themeConfig.footer` 等于只在首页出现
- fix(site): 底部联系邮箱换号，说明文案收窄为一句（地址只在 `data/site.json` 存一处，改一处即全站生效）
- feat(products): 路由改为一产品一目录 `products/<id>/`，`/` 从 TableFlow 首页变成产品目录页，侧栏按产品分组
- feat(data): `data/site.json` 立为站点品牌唯一真源，`data/products.json` 的 `visibility` 决定谁进目录
- feat(theme): 新增 `<SiteHero/>` `<ProductDirectory/>` 与各产品下载按钮组件；`<Fact/>` `<ReleaseInfo/>` `<ProductOverview/>` 改为按产品取内容源
- feat(assets): 站点与产品图标按约定路径落 `public/assets/<id>/`，缺图时目录卡片回落字母标记
- refactor(assets): 删掉根目录那张 1.4 MB 的 `public/assets/icon.png`
- docs(content): 逐字副本登记表 `data/mirrors.json`（站点路径 ↔ 开发仓源路径 + 两侧哈希 + 同步日期与落后原因）
- chore(lint): 注册表与页面一致性、逐字副本哈希、裸事实三重守卫随新目录结构更新
- docs: 补建本文件；删掉已失效的 `PHONE-RUNTIME.md`、`RENAME.md` 与两份 agent 交接稿

## 2026-10-05

- docs(deploy): 站点落 Cloudflare Pages——补 Pages/Workers 判据与自定义域步骤 `aeb2984`

## 2026-10-04

- feat(deploy): 站点落 Cloudflare Pages——补工作区 packages 字段修构建机，加 sitemap 与 robots `2c33e35`
- chore: 清干净后端残留——文档不再命令重建，依赖不再带原生包 `0d97684`
- refactor!: 撤回全部后端，站点定为纯静态（撤回前状态见标签 `pre-static-only`）`d6d9d95`
- docs(plan): 后端改 Vercel + 反代域名，记录推翻项与待决问题 `d59ba27`
- docs(plan): 公开站点 + 会员私密内容方案（已否决，被上一条推翻）`f55ef39`
- feat(deploy): 绑非回环地址时打暴露面告警，补 Tailscale 访问路径 `89b649d`
- fix(deploy): shell 变量一律 `${VAR}`，消除非 UTF-8 locale 下的未定义变量崩溃 `84d2ba3`
- chore(verify): 失败步骤落盘全量日志并先打印首个错误块 `4a51a01`
- fix(tests): 部署演练各用独立产物目录，消除互相删包的竞态 `52bc9b9`
- fix(runtime): 端口交给内核分配，消除并发演练互相抢端口 `ce2e924`
- docs(deploy): 修正手机侧安装顺序，驱动试验由 install 将切换前把关 `b6a840f`
- chore(release): 运行时版本从 1.0.0 起算 `84b002e`
- fix(site): 侧栏重复条目与 revision 文案重复，pnpm 构建脚本策略显式化 `e6668fe`
- docs(handoff): 客户端接入与手机部署交接，检查清单落到证据 `b643c03`
- feat(runtime): Hono + SQLite/Drizzle 提案服务与 Termux 部署链 `9653532`
- fix(content): 漂移检查不再被 Git revision 掩护，历史 revision 不可变 `9e8a886`

## 2026-10-03

- chore: 建立可复核基线（内容与站点仓现状，手机运行改造前）`c104ca0`
