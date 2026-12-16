# TableFlow 真实网页图文教程验证

验证日期：2026-12-16。范围为快速上手、开发者反馈及使用指南镜像；不涉及产品功能或版本变更。

## 真实操作与截图

- 网页：<https://the-internet.herokuapp.com/tables>，对应开源项目 saucelabs/the-internet 的 Data Tables 演示。
- 使用本机 TableFlow 发行构建 dist-chrome，manifest 版本 2.1.3，在独立 Chromium 配置中加载扩展。
- 实际选择 Example 2，保留 Last Name、First Name、Due 三列，采集当前页、预览、下载 example-2.xlsx。
- 读取实际下载工作簿，得到 1 行表头、4 行数据：Smith / John / $50.00；Bach / Frank / $51.00；Doe / Jason / $100.00；Conway / Tim / $50.00。
- 从设置打开采集调试控制台：主面板已选第二张表，TF Debug 首次仍默认 native-0；手动切换 native-1 后，用行着色确认 Example 2，并捕获 DOM 快照。
- 实际下载 tf-debug-report JSON，核对 selected.tableId 为 native-1，快照为 6 列、5 个 DOM 行、4 个 tbody 数据行，diagnostics.path 为 table#table2。
- 本例网页没有故障。截图用于教选表、核对与导出，并未伪造失败提示。
- 未点击网页 edit / delete，未提交表单或发送反馈邮件。单页导出不使用翻页额度；隔离环境阻断授权域请求，没有模拟账户余额或扣费成功。

六张 WebP 由实际截图裁切并添加文字、矩形标注。real-debug-select.webp 明确将同一现场的两个局部上下排列。来源、修改说明及上游 Apache-2.0 许可保存在 public/guide/real-site-captures-LICENSE.txt；两张调试配图及许可也已复制到开发仓。

## 用户阅读与一致性

- 截图标注与操作顺序分别核对，明确单表点击卡片、TF Debug 独立选表、重扫后复核、快照含表头行以及三种 JSON 的区别。
- 配图可点击查看原图；反馈模板使用可复制的文本代码块，避免手机整页横向溢出。
- 三份镜像逐字节核对；使用指南先改开发仓，再同步门户与登记哈希。
- 内容事实与下载清单没有变化，生成器保持原 content revision；未新增依赖或重复硬编码下载版本。

## 校验

- pnpm validate：契约 20/20、客户端一致性夹具 13/13、内容流水线 52/52 通过；三份镜像一致。
- pnpm build：完成静态站点生成及死链检查。
- 开发仓使用 Node 24.18.0 运行 pnpm version:check：6/6，版本 2.1.3。
- 开发仓使用指南的 10 个 /guide/ 资源引用均存在；两张新调试配图与门户字节一致。
- Playwright 打开构建后的 quickstart、troubleshoot、usage-guide；桌面 1440px 与手机 390px 检查配图加载、可点击原图及整页横向溢出。

本轮仅修改文档和图片，未运行与本次变更无关的产品单元及完整 E2E 套件。
