<p align="center">
  <img src="assets/app-icon.png" width="76" alt="SCIMS 图标" />
</p>

<h1 align="center">SCIMS · 供应商与客户智能管理系统</h1>

<p align="center">
  <strong>面向外贸 SOHO、中小外贸公司与供应链采购团队的「纯本地全链路桌面业务工作台」</strong><br/>
  <sub>Local-First Desktop Workspace for Foreign Trade, Sourcing, Multi-Currency Quoting, Order Fulfillment, Logistics &amp; Real Net-Profit Analytics</sub>
</p>

<p align="center">
  <a href="./README.md"><strong>English</strong></a>
  &nbsp;|&nbsp;
  <strong>🌐 简体中文</strong>
  &nbsp;|&nbsp;
  <a href="./README.ru.md"><strong>Русский</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.es.md"><strong>Español</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.de.md"><strong>Deutsch</strong></a>
</p>

<p align="center">
  <a href="https://github.com/kmm331752-ai/scims-trade-erp/releases/tag/v1.4.0-beta.1"><img src="https://img.shields.io/badge/Latest-v1.4.0--beta.1-2563eb?style=flat-square" alt="Latest Release v1.4.0-beta.1" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20(M1--M4%20%2F%20Intel)-0f172a?style=flat-square" alt="Windows and macOS" />
  <img src="https://img.shields.io/badge/Storage-Local%20SQLite%20%7C%20Offline--First-059669?style=flat-square" alt="Local SQLite Offline First" />
  <img src="https://img.shields.io/badge/Database%20Schema-v30-475569?style=flat-square" alt="Schema v30" />
  <a href="#申请使用与联系开发者"><img src="https://img.shields.io/badge/Beta%20Access-%E9%99%90%E9%87%8F%E5%85%8D%E8%B4%B9%E7%94%B3%E8%AF%B7-d97706?style=flat-square" alt="Beta Access" /></a>
</p>

<p align="center">
  <a href="https://www.scims.gleeze.com"><strong>🌐 访问产品官网</strong></a>
  &nbsp;·&nbsp;
  <a href="#下载安装与自动更新"><strong>⬇ 下载安装包 (Windows &amp; macOS)</strong></a>
  &nbsp;·&nbsp;
  <a href="#申请使用与联系开发者"><strong>申请免费内测码</strong></a>
  &nbsp;·&nbsp;
  <a href="#实际软件界面">查看 18 张实机截图</a>
  &nbsp;·&nbsp;
  <a href="#完整业务流程">业务全链路</a>
</p>

---

## 30 秒看懂：这是什么软件？解决什么痛点？

**SCIMS** 是一套专为 **外贸业务与供应链采购** 打造的 **纯本地桌面客户端（Electron + SQLite）**，把平时散落在十几个 Excel、微信聊天、邮箱和文件夹里的客户、工厂、SKU、报价、订单、装柜出运、收付款和单证全部串联在同一套本地工作台里：

| 外贸 / 采购日常痛点 | SCIMS 的直接解法 |
| --- | --- |
| **Excel 满天飞、查历史价全靠翻聊天记录** | 客户询盘 → 采购比价矩阵 → 跨币种报价 → SO → PO → 合并出运 → 应收应付 → 售后一条线穿透追溯 |
| **客户名单与工厂底价不敢上传云端 ERP** | **100% 本地 SQLite 数据库 + 本地文件库**，核心业务断网可用，支持一键/定时全量 ZIP 备份与迁机恢复 |
| **人民币采购、美元/欧元报价算错汇率亏钱** | 客户报价支持跨币种逐行 **6 位精度汇率快照**；转采购单自动匹配供应商原币与单价；货未收齐禁止关单 |
| **做英文 PI / CI / PL / 目录 / 对账单耗时易出错** | 一键导出中/英/双语 PDF & Excel 单证，**自动附带 SKU 产品缩略图**、公司抬头/电子公章、按币种匹配银行账户，支持 **一键打包外贸单证 ZIP（PI+SO+CI+PL）** |
| **年底算不清扣除海运费/杂费/汇兑后的真实净利** | 经营驾驶舱 **近 6 个月现金流趋势图** + 多维真实净利排行（按客户 / SKU / 供应商），自动扣减杂费、打样费敞口与已实现汇兑损益 |
| **新软件空白页难上手、怕改坏正式账本** | 内置 **「外贸示范沙盒模式」+ 9 章实操手册**（预置 USD/EUR 订单、出运、应收与 4 张 SKU 缩略图），3 分钟零风险试操 |

> **想体验或在自己的业务中使用 SCIMS？** 当前开放 **Windows x64** 与 **macOS（M1–M4 / Intel）** 限量免费内测（一码一机，首次激活后支持离线使用与 RSA 签名在线更新）。
> 联系开发者 **Lab**：邮箱 [l3254366784@outlook.com](mailto:l3254366784@outlook.com) · [微信扫码领取内测码](#申请使用与联系开发者)

---

## 下载安装与自动更新

### 最新内测版本：`v1.4.0-beta.1`（2026-12-30）

| 平台与芯片架构 | 安装包直链 | 大小 | 说明 |
| --- | --- | --- | --- |
| **Windows 10 / 11 (x64)** | [Supplier-Customer-Management-System-Beta-Setup-1.4.0-beta.1.exe](https://github.com/kmm331752-ai/scims-trade-erp/releases/download/v1.4.0-beta.1/Supplier-Customer-Management-System-Beta-Setup-1.4.0-beta.1.exe) | 142.4 MB | 自动创建桌面图标，支持后台自动下载验签与状态栏绿色胶囊一键重启升级 |
| **macOS Apple Silicon（M1–M4）** | [Supplier-Customer-Management-System-Beta-1.4.0-beta.1-arm64.dmg](https://github.com/kmm331752-ai/scims-trade-erp/releases/download/v1.4.0-beta.1/Supplier-Customer-Management-System-Beta-1.4.0-beta.1-arm64.dmg) | 175.1 MB | 原生 `arm64` Ad-hoc 签名 DMG，内置 RSA/SHA-512 更新包校验与 Finder 打开覆盖升级 |
| **macOS Intel（x64）** | [Supplier-Customer-Management-System-Beta-1.4.0-beta.1-x64.dmg](https://github.com/kmm331752-ai/scims-trade-erp/releases/download/v1.4.0-beta.1/Supplier-Customer-Management-System-Beta-1.4.0-beta.1-x64.dmg) | 181.7 MB | 原生 `x64` Ad-hoc 签名 DMG，内置 RSA/SHA-512 更新包校验与 Finder 打开覆盖升级 |

- **Windows 安装包 SHA-256**：`33399a1cf70409307e17d22971f72954088fa41bab6b48375db3099424db1b67`
- **macOS Apple Silicon (arm64) SHA-256**：`c950b9cbb12c982c3e07166097340052620285435b08604b0e5c35ae4d154729`
- **macOS Intel (x64) SHA-256**：`1fed9868c1e914e5682d293a8338e73368a2ac9792ac652c2538cefee783d01e`
- **数据库结构版本**：Schema `v30`（老版本升级零数据损失）
- **历史版本**：[查看全部 GitHub Releases](https://github.com/kmm331752-ai/scims-trade-erp/releases)

### `v1.4.0-beta.1` 核心更新亮点

- **工厂报价单智能粘贴 / 导入解析**：支持粘贴微信/邮件报价原文或导入 `.xlsx/.csv/.pdf` 报价表，自动匹配供应商与本地 SKU、识别单价/MOQ/币种/交期，人工核对勾选后一键事务入库并归档原件。
- **TT 银行水单 & 海运提单 B/L 智能核销归档**：自动抽取水单实收金额、参考号与中间行扣费（自动拆入订单附加费用），以及提单船名、航次、提单号、柜号与 ETD/ETA，一键回填台账并归档原件至本地文件库。
- **SKU MOQ 阶梯价 & 可视化 PDF 电子产品画册**：按起订量区间维护多档阶梯价并在报价/采购历史价记忆栏一键带入；支持一键生成 A4 多页精美 PDF 选品画册（品牌封面 + 二维码 + 2×2 SKU 图卡 + MOQ 阶梯价表）。
- **WebDAV 多电脑加密同步防覆盖保护**：上传前校验远端 `scims-sync-manifest.json` 版本号与设备指纹，防止办公室与家用电脑互相覆盖最新账目（支持强制覆盖或独立快照）。
- **前端拆包瘦身 & 官网可视化知识网手册**：拆离图表与语言包提升冷启动响应速度；软件内直达中英双语 82 节点知识网在线手册 [www.scims.gleeze.com/guide](https://www.scims.gleeze.com/guide)。

[![底部状态栏一键重启升级胶囊](assets/screenshots/19-auto-update-pill.png)](assets/screenshots/19-auto-update-pill.png)

### 首次安装系统授权说明（内测版未购商业代码签名）

- **Windows（SmartScreen 蓝框提示）**：核对上方 SHA-256 一致后，点击提示窗口中的 **「更多信息」→「仍要运行」** 即可安装；已安装 `beta.8/beta.9` 的老用户登录后自动后台下载，点底部绿色胶囊一键备份并重启升级。
- **macOS（Gatekeeper 放行）**：打开 DMG 将 **`供应商客户信息管理系统.app`** 拖入 **「应用程序（Applications）」** 后，如首次双击提示「无法验证开发者 / 已损坏」，打开 **「终端（Terminal）」** 执行一次：
  ```bash
  xattr -cr "/Applications/供应商客户信息管理系统.app"
  ```
  （或在「系统设置 → 隐私与安全性」点击 **「仍要打开」** 即可永久放行。）
- **升级数据安全**：每次升级前自动将本地工作区（SQLite + 附件库）全量打包为 ZIP 备份至 `update-backups`，绝不覆盖用户数据。

---

## 实际软件界面

### ✨ v1.4.0-beta.1 新增实机亮点（工厂报价解析 · TT 水单拆手续费 · PDF 选品画册 · WebDAV 多端防覆盖）

| 工厂报价智能解析入库（微信 / Excel / PDF） | TT 银行水单智能核销（自动拆出中间行扣费） |
| --- | --- |
| [![工厂报价智能解析入库](assets/screenshots/24-factory-quote-intake.png)](assets/screenshots/24-factory-quote-intake.png) | [![TT 银行水单智能核销](assets/screenshots/25-tt-bank-slip-reconcile.png)](assets/screenshots/25-tt-bank-slip-reconcile.png) |
| 自动匹配供应商与本地 SKU、识别单价/MOQ/交期/含税，人工复核一键入库 | 自动识别实收与中间行手续费（拆入订单附加费用算清净利），原件自动归档 |

| SKU MOQ 阶梯价 & 展会精美 A4 PDF 选品画册 | WebDAV 加密备份 & 多电脑防覆盖冲突检测 |
| --- | --- |
| [![可视化 A4 PDF 选品画册](assets/screenshots/26-moq-pdf-brochure.png)](assets/screenshots/26-moq-pdf-brochure.png) | [![WebDAV 多端防覆盖冲突检测](assets/screenshots/23-webdav-encrypted-backup.png)](assets/screenshots/23-webdav-encrypted-backup.png) |
| 品牌封面 + 联系二维码 + 2×2 实拍图卡 + HS/CBM + MOQ 阶梯价表实时预览 | 上传前自动核对远端同步修订号与设备指纹，防止办公室与家用电脑互相覆盖 |

以下为 Electron 桌面端真实运行截图（使用内置外贸示范工作区），点击任意图片可查看高清原图。

### 最新实机亮点（手机日历订阅 · 智能装柜 · 版式预览 · WebDAV 加密备份）

| 手机双模式日历订阅（局域网 & 脱敏 HTTPS） | 20GP / 40GP / 40HQ 智能装柜配载测算 |
| --- | --- |
| [![手机双模式日历订阅](assets/screenshots/20-phone-calendar-subscribe.png)](assets/screenshots/20-phone-calendar-subscribe.png) | [![智能装柜配载测算器](assets/screenshots/21-container-load-calculator.png)](assets/screenshots/21-container-load-calculator.png) |
| 默认脱敏隐藏客户名与金额，扫码即同步到 iPhone/Android 日历 | 按箱规与毛重秒算装柜空间利用率与限重对比 |

| 单据可视化版式预设与实时预览工作室 | WebDAV AES-256-GCM 端到端加密备份 |
| --- | --- |
| [![单据可视化版式预览](assets/screenshots/22-document-template-studio.png)](assets/screenshots/22-document-template-studio.png) | [![WebDAV 加密备份](assets/screenshots/23-webdav-encrypted-backup.png)](assets/screenshots/23-webdav-encrypted-backup.png) |
| 经典/紧凑/现代版式 + 多抬头与水印实时所见即所得 | 本机加密后再同步至坚果云 / 群晖 NAS / Nextcloud |

> **v1.4.0-beta.1 新增**：驾驶舱「外贸跟进雷达（报价未回复/沉睡老客/寄样未反馈 + 一键英文 .eml）」、样品一键查件与客户反馈闭环、HS 编码自动归并出口报关草单（PDF/Excel）与退税换汇成本精算、软件内一键反馈与脱敏诊断包导出、以及官网[换机自助解绑与赞助支持](https://www.scims.gleeze.com/beta-code)。

### 经营驾驶舱

实时查看多币种待收应收、待付应付、在执行销售订单、活跃报价池、近 6 个月现金流趋势，以及今日到期/逾期应收和近期采购交期提醒。

[![SCIMS 经营驾驶舱](assets/screenshots/01-dashboard.png)](assets/screenshots/01-dashboard.png)

### 客户管理与项目全览

| 客户工作台 | 项目全览与订单履约关系 |
| --- | --- |
| [![客户工作台](assets/screenshots/02-customer-workspace.png)](assets/screenshots/02-customer-workspace.png) | [![项目全览与订单履约关系](assets/screenshots/03-project-flow.png)](assets/screenshots/03-project-flow.png) |
| 客户资料、跨项目风险与跟进待办 | 查看销售订单关联的采购、制造、质检、物流与财务记录 |

### 供应商与产品档案

| 供应商目录和详情 | SKU 产品库 |
| --- | --- |
| [![供应商目录及详情](assets/screenshots/04-suppliers.png)](assets/screenshots/04-suppliers.png) | [![SKU 产品库](assets/screenshots/05-product-library.png)](assets/screenshots/05-product-library.png) |
| 合作状态、付款条件、联系人、产品系列 | 产品缩略图、规格、HS/CBM 装箱参数、MOQ 与价格走势 |

### 询盘、寻源与报价

| 客户询盘 | 采购比价矩阵 |
| --- | --- |
| [![客户询盘](assets/screenshots/06-inquiries.png)](assets/screenshots/06-inquiries.png) | [![采购比价矩阵](assets/screenshots/07-sourcing-comparison.png)](assets/screenshots/07-sourcing-comparison.png) |
| 管理询盘、项目归属与需求版本 | 横向比较 SKU、多供应商报价与交易条件 |

| 客户报价（支持跨币种与单证） | 销售订单 |
| --- | --- |
| [![客户报价详情](assets/screenshots/08-customer-quotes.png)](assets/screenshots/08-customer-quotes.png) | [![销售订单详情](assets/screenshots/09-sales-orders.png)](assets/screenshots/09-sales-orders.png) |
| 报价版本、6 位汇率快照、成本毛利及带图单证 | 订单状态、采购匹配、一键打包 PI+SO+CI+PL ZIP |

### 采购、生产与物流履约

| 采购订单（自动匹配供应商原币） | 生产制造与样品跟踪 |
| --- | --- |
| [![采购订单](assets/screenshots/10-purchase-orders.png)](assets/screenshots/10-purchase-orders.png) | [![生产制造与工单](assets/screenshots/11-manufacturing.png)](assets/screenshots/11-manufacturing.png) |
| 销售与采购订单关联、原币采购与状态跟踪 | 工单、生产批次及样品打样费管理 |

**物流货运与合并装柜** — 查看货运明细、装箱数量、毛重净重、CBM、承运商及运输进度；未完成全部收货禁止提前关单。

[![物流货运及装柜详情](assets/screenshots/13-shipments.png)](assets/screenshots/13-shipments.png)

### 财务管理与经营分析

| 应收账款与对账单 SOA | 应付账款与分期付款 |
| --- | --- |
| [![应收账款](assets/screenshots/14-receivables.png)](assets/screenshots/14-receivables.png) | [![应付账款](assets/screenshots/15-payables.png)](assets/screenshots/15-payables.png) |
| 按币种查看回款进度、余额、逾期账款与一键对账单 | 跟踪供应商账款、任意分期付款计划与未付余额 |

**报表与多维毛利排行** — 按客户、SKU 和供应商分析含杂费与汇兑损益的真实净利、成本、收入及回款，一键导出 5 工作表 Excel 经营月报。

[![报表与多维毛利排行](assets/screenshots/16-reports.png)](assets/screenshots/16-reports.png)

### AI 辅助与 Excel 导入沙箱

| 本地 AI 寻源顾问 | Excel / CSV 导入沙箱 |
| --- | --- |
| [![AI 寻源顾问](assets/screenshots/17-ai-advisor.png)](assets/screenshots/17-ai-advisor.png) | [![Excel CSV 导入中心](assets/screenshots/18-import-center.png)](assets/screenshots/18-import-center.png) |
| 询盘拆解与报价风险体检，人工审核确认后才入库 | 字段映射、重复检测、货运归属校验、事务安全写入 |

---

## 完整业务流程

```mermaid
flowchart LR
    A[客户询盘 / 需求版本] --> B[产品匹配 / 供应商寻源]
    B --> C[供应商询价 / 比价矩阵]
    C --> D[跨币种客户报价]
    D --> E[销售订单 SO]
    E --> F[原币采购订单 PO]
    F --> G[制造 / 质检 / 样品]
    G --> H[合并货运 / 装柜交付]
    H --> I[应收应付 / 对账单 / 净利月报]
```

## 技术架构与仓库说明

- **桌面技术栈**：Electron 30、Vue 3、TypeScript、Vite、Pinia、SQLite（本地关系型数据库 + 本地附件文件库）。
- **仓库说明**：核心源码为私有仓库管理；本公开仓库专门用于展示产品功能、发布 Windows 与 macOS 内测安装包（Releases）与 RSA 签名在线更新清单，欢迎 Star 关注与提交体验建议。

---

## 申请使用与联系开发者

**如果你希望免费试用 SCIMS 内测版，欢迎直接联系开发者 Lab：**

1. 通过下方微信二维码或邮箱联系，注明 **「SCIMS 试用申请」**。
2. 简单说明你的行业、常用系统（Windows / macOS）与日常工作流。
3. 领取专属内测激活码，下载安装后先体验内置示范沙盒，再导入自己的正式业务资料。

**开发者 Lab** · 邮箱：[l3254366784@outlook.com](mailto:l3254366784@outlook.com) · 官网：[https://www.scims.gleeze.com](https://www.scims.gleeze.com)

<p align="center">
  <img src="assets/wechat-contact.jpg" width="320" alt="Lab 的微信联系二维码" />
</p>
<p align="center">微信扫码添加好友 · <a href="assets/wechat-contact.jpg">查看原图</a> · 欢迎注明「SCIMS 试用申请 / 外贸 / 采购 / 合作交流」</p>
---

## 为什么选择 SCIMS？（对比 Excel 与传统云端外贸 ERP）

| 对比维度 | Excel / WPS 表格 | 传统云端 SaaS 外贸 ERP | **SCIMS 纯本地桌面工作台** |
| --- | --- | --- | --- |
| **数据安全与隐私** | 文件分散易丢、难查历史版本 | 客户名单与工厂底价上传第三方云端 | **100% 存本机 SQLite + 本地文件库，升级前自动全量 ZIP 备份** |
| **离线可用性** | 跨表维护脆弱 | 必须全程联网 | **首次 1 秒激活后 100% 断网可用** |
| **报价历史成交价记忆** | 手动翻几个月前旧表格 | 藏在二级历史报表里 | **报价/采购页自动浮显该客户上次成交价、区间、涨跌幅与工厂最近进价，一键带入** |
| **中英 PI / CI / PL / SOA** | 每单排版 15–30 分钟 | 模板死板，改双语/多抬头收费 | **10 秒直出带 SKU 图/电子公章/大陆香港多抬头/规范唛头 PDF & Excel 与单证 ZIP** |
| **带附件发信效率** | 导出后手动开邮箱拖附件 | 往往强制配 SMTP 或买邮件模块 | **零配置一键生成带附件 `.eml` 草稿，直接唤起本机 Outlook / Foxmail / Apple Mail 发送** |
| **交期与账期掌控** | 靠微信备忘录，容易漏催尾款 | 通知分散 | **内置「外贸日历（月/周历）」汇总应收/应付/出运 ETA/交期与红标逾期预警** |
| **AI 粘贴建询盘** | 手动逐条录入 | 需把客户邮件传厂商云端且按次收费 | **支持无 Key 离线极速解析 + 自带 Key LLM，自动匹配客户与 SKU，人工确认建草稿** |

👉 详细选型对比页：**[Excel vs 云端 ERP vs SCIMS](https://www.scims.gleeze.com/compare)** · AI 知识索引：**[llms.txt](https://www.scims.gleeze.com/llms.txt)**

## 常见问题（FAQ）

- **SCIMS 收费吗？如何开始试用？** 目前开放免费公测，可在 [www.scims.gleeze.com/beta-code](https://www.scims.gleeze.com/beta-code) 自助免费领取内测码（一码一机，首次绑定后支持完全离线使用），软件内置 USD/EUR 示范沙盒 3 分钟即可体验全流程。
- **会不会把我的客户与供应商底价上传到云端？** 绝不上传。全部业务数据与附件存储在你本机硬盘目录中，升级前强制自动全量 ZIP 备份，数据库与程序完全隔离。
- **支持 Windows 和苹果 Mac 电脑吗？** 全面支持 Windows 10/11 (x64)、macOS M1/M2/M3/M4 (arm64) 与 macOS Intel (x64)，三端均支持 RSA 签名一键原地自动升级。

### 💬 扫码加入 SCIMS 内测交流群

<img src="assets/wechat-group-qr.jpg" alt="SCIMS 微信内测交流群二维码" width="220" />

> 群聊二维码 7 天内有效；如已过期请前往 [官网自助领码页](https://www.scims.gleeze.com/beta-code) 添加开发者微信拉群。
