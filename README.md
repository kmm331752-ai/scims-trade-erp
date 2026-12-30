<p align="center">
  <img src="assets/app-icon.png" width="76" alt="SCIMS Logo" />
</p>

<h1 align="center">SCIMS · Supplier &amp; Customer Intelligence Desktop</h1>

<p align="center">
  <strong>Local-First Desktop Workspace for International Trade, Sourcing, Multi-Currency Quoting, Order Fulfillment &amp; Real Net-Profit Analytics</strong><br/>
  <sub>面向外贸 SOHO、中小外贸公司与供应链采购团队的纯本地全链路桌面工作台</sub>
</p>

<p align="center">
  <strong>🌐 English</strong>
  &nbsp;|&nbsp;
  <a href="./README.zh-CN.md"><strong>简体中文</strong></a>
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
  <a href="#request-beta-access--contact"><img src="https://img.shields.io/badge/Beta%20Access-Free%20Invite-d97706?style=flat-square" alt="Free Beta Invite" /></a>
</p>

<p align="center">
  <a href="https://www.scims.gleeze.com"><strong>🌐 Official Website</strong></a>
  &nbsp;·&nbsp;
  <a href="#download-install--auto-update"><strong>⬇ Download (Windows &amp; macOS)</strong></a>
  &nbsp;·&nbsp;
  <a href="#request-beta-access--contact"><strong>Request Free Beta Code</strong></a>
  &nbsp;·&nbsp;
  <a href="#product-screenshots">Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#end-to-end-trade-workflow">Workflow</a>
</p>

---

## What Is SCIMS? (30-Second Overview)

**SCIMS** is a **100% local-first desktop application (Electron + SQLite)** built for **exporters, importers, trading companies, SOHO traders, and sourcing teams**. Instead of juggling 18 disconnected spreadsheets, chat threads, and email folders, SCIMS unifies your entire trade pipeline on your own computer:

| Everyday Trade & Sourcing Pain Point | How SCIMS Solves It |
| --- | --- |
| **Scattered Excel sheets & lost quote history** | Full end-to-end traceability: Customer Inquiry → Sourcing Matrix → Multi-Currency Quote → Sales Order → Purchase Order → Consolidated Shipment → AR/AP → After-Sales |
| **Unwilling to upload customer lists & factory prices to cloud SaaS** | **100% local SQLite database + managed File Vault**, works completely offline with one-click & scheduled ZIP full backups |
| **FX mistakes when buying in CNY and quoting in USD/EUR** | Line-level **6-decimal FX snapshots** on cross-currency quotes; POs auto-match supplier currency & unit cost; receipt-gated order closing prevents premature closure |
| **Slow PDF/Excel paperwork & wrong bank accounts** | One-click bilingual PDF & Excel export (**Quotation, PI, CI, PL, SO, PO, RFQ, Catalog, SOA**) with **SKU thumbnails**, company letterhead/stamp, currency-matched bank details, and **one-click Trade Bundle ZIP (PI+SO+CI+PL)** |
| **Unclear real net profit after freight, extras & FX gain/loss** | Executive **6-Month Cashflow Trend** + multi-dimensional profit rankings (by Customer / SKU / Supplier) deducting extra costs, sample exposure & realized FX gain/loss |
| **Empty-screen onboarding friction** | Built-in **Demo Sandbox** (complete USD & EUR trade orders, shipments, receivables & SKU thumbnails) + 9-chapter interactive guide |

> **Want to try SCIMS in your own workflow?** Free invite-only beta is open for **Windows x64** and **macOS (Apple Silicon M1–M4 & Intel)** — 1 code binds 1 device, works offline after initial activation, with signed update checks.
> Contact developer **Lab**: [l3254366784@outlook.com](mailto:l3254366784@outlook.com) · [WeChat QR Code](#request-beta-access--contact)

---

## Download, Install & Auto-Update

### Latest Beta Release: `v1.4.0-beta.1` (2026-12-30)

| Platform | Installer Direct Download | Size | Notes |
| --- | --- | --- | --- |
| **Windows 10 / 11 (x64)** | [Supplier-Customer-Management-System-Beta-Setup-1.4.0-beta.1.exe](https://github.com/kmm331752-ai/scims-trade-erp/releases/download/v1.4.0-beta.1/Supplier-Customer-Management-System-Beta-Setup-1.4.0-beta.1.exe) | 142.4 MB | Auto desktop shortcut + silent background update & one-click restart pill |
| **macOS Apple Silicon (M1–M4)** | [Supplier-Customer-Management-System-Beta-1.4.0-beta.1-arm64.dmg](https://github.com/kmm331752-ai/scims-trade-erp/releases/download/v1.4.0-beta.1/Supplier-Customer-Management-System-Beta-1.4.0-beta.1-arm64.dmg) | 175.1 MB | Native `arm64` ad-hoc signed DMG + RSA/SHA-512 verified DMG updater |
| **macOS Intel (x64)** | [Supplier-Customer-Management-System-Beta-1.4.0-beta.1-x64.dmg](https://github.com/kmm331752-ai/scims-trade-erp/releases/download/v1.4.0-beta.1/Supplier-Customer-Management-System-Beta-1.4.0-beta.1-x64.dmg) | 181.7 MB | Native `x64` ad-hoc signed DMG + RSA/SHA-512 verified DMG updater |

- **Windows EXE SHA-256**: `33399a1cf70409307e17d22971f72954088fa41bab6b48375db3099424db1b67`
- **macOS Apple Silicon (arm64) SHA-256**: `c950b9cbb12c982c3e07166097340052620285435b08604b0e5c35ae4d154729`
- **macOS Intel (x64) SHA-256**: `1fed9868c1e914e5682d293a8338e73368a2ac9792ac652c2538cefee783d01e`
- **Database Schema**: `v30` (zero-migration, lossless upgrades)
- **All Releases**: [View GitHub Releases](https://github.com/kmm331752-ai/scims-trade-erp/releases)

### What's New in `v1.4.0-beta.1`

- **Smart Factory Quote Intake**: Paste messy WeChat/email quotes or import `.xlsx/.csv/.pdf` factory price sheets to auto-match Supplier & local SKUs, extract unit prices, MOQ, currency & lead time, and commit atomically after human review.
- **TT Bank Slip & Bill of Lading (B/L) Smart Reconciliation**: Parse remittance amount, reference & intermediary bank charges (`Bank Fee` auto-split into Order Extra Costs) into Receivables, and extract vessel/voyage/B/L/container/ETD/ETA into Shipments with File Vault archiving.
- **SKU MOQ Tiered Pricing & Visual PDF Product Brochure**: Maintain multi-tier MOQ pricing per SKU with 1-click tier pills inside Price Memory, and export multi-page A4 visual PDF Product Brochures (cover + QR code + 2×2 SKU photo grid + MOQ tables).
- **WebDAV Multi-PC Encrypted Sync Conflict Guard**: Checks remote `scims-sync-manifest.json` revision & device ID before uploading encrypted backups to prevent cross-PC overwrites.
- **Renderer Bundle Slimming & Interactive Knowledge-Graph Guide**: Faster startup via split ECharts/ZRender & locale chunks, plus in-app links to the bilingual 82-node Knowledge Graph guide at [www.scims.gleeze.com/guide](https://www.scims.gleeze.com/guide).

[![Status Bar One-Click Auto-Update Pill](assets/screenshots/19-auto-update-pill.png)](assets/screenshots/19-auto-update-pill.png)

### First-Launch OS Authorization (Beta Builds Without Paid Commercial Certs)

- **Windows (SmartScreen)**: Beta installers are not yet signed with a paid Microsoft Authenticode certificate. Verify the SHA-256 above, then click **More info → Run anyway** in SmartScreen.
- **macOS (Gatekeeper)**: Open the DMG and drag **`供应商客户信息管理系统.app`** into **Applications**. On first launch, if macOS says the developer cannot be verified or the app is damaged, run once in **Terminal**:
  ```bash
  xattr -cr "/Applications/供应商客户信息管理系统.app"
  ```
  (Or go to **System Settings → Privacy & Security → Open Anyway**.)
- **Safe Upgrades**: Every update verifies RSA manifest signatures + SHA-512 checksums and automatically creates a full workspace ZIP backup (`update-backups`) before installing.

---

## Product Screenshots

### ✨ v1.4.0-beta.1 New Highlights (Factory Quote Intake · TT Bank Slip · MOQ PDF Brochure · Multi-PC Guard)

| Smart Factory Quote Intake (WeChat / Excel / PDF) | TT Bank Slip Smart Reconciliation & Auto Bank-Fee Split |
| --- | --- |
| [![Smart Factory Quote Intake](assets/screenshots/24-factory-quote-intake.png)](assets/screenshots/24-factory-quote-intake.png) | [![TT Bank Slip Smart Reconciliation](assets/screenshots/25-tt-bank-slip-reconcile.png)](assets/screenshots/25-tt-bank-slip-reconcile.png) |
| Auto-match Supplier & local SKUs, unit price, MOQ & lead time with human review | Auto-extract received amount & split intermediary Bank Fee into Order Extra Costs |

| SKU MOQ Tiered Pricing & Visual A4 PDF Brochure | WebDAV AES-256-GCM + Multi-PC Sync Conflict Guard |
| --- | --- |
| [![Visual A4 PDF Product Brochure](assets/screenshots/26-moq-pdf-brochure.png)](assets/screenshots/26-moq-pdf-brochure.png) | [![WebDAV Multi-PC Conflict Guard](assets/screenshots/23-webdav-encrypted-backup.png)](assets/screenshots/23-webdav-encrypted-backup.png) |
| Live A4 preview with cover QR, 2×2 SKU photos, HS/CBM & MOQ price tables | Checks remote sync manifest revision before upload to prevent cross-PC overwrites |

All screenshots are captured from the live Electron desktop app using the built-in Demo Sandbox. Click any image for full resolution.

### Latest Live Highlights (Phone Calendar Sync · Container Optimizer · Template Studio · WebDAV AES-256)

| Dual-Mode Phone Calendar Subscription (LAN QR & HTTPS) | 20GP / 40GP / 40HQ Container Load Optimizer |
| --- | --- |
| [![Phone Calendar Subscription](assets/screenshots/20-phone-calendar-subscribe.png)](assets/screenshots/20-phone-calendar-subscribe.png) | [![Container Load Optimizer](assets/screenshots/21-container-load-calculator.png)](assets/screenshots/21-container-load-calculator.png) |
| Privacy-masked QR sync to iPhone/Android calendars | Live visual fill ratio & payload check across containers |

| Visual Document Template Live Preview Studio | WebDAV AES-256-GCM Encrypted Cloud Backup |
| --- | --- |
| [![Document Template Studio](assets/screenshots/22-document-template-studio.png)](assets/screenshots/22-document-template-studio.png) | [![WebDAV Encrypted Backup](assets/screenshots/23-webdav-encrypted-backup.png)](assets/screenshots/23-webdav-encrypted-backup.png) |
| Classic/Compact/Modern presets, watermarks & live PI/CI preview | Local AES-256-GCM encryption to Synology NAS / Nextcloud / Nutstore |

> **New in v1.4.0-beta.1**: Trade Follow-Up Radar (unreplied quotes 3/7/14d+, dormant buyers 90d+, pending samples + 1-click English `.eml`), 1-click DHL/FedEx/UPS/SF sample tracking & customer sign-off feedback, HS-merged Export Customs Declaration Drafts (PDF/Excel) with export tax rebate & FX exchange-cost profit math, in-app 1-click Feedback & Sanitized Diagnostics ZIP export, plus [Self-Service Device Unbind & Sponsorship](https://www.scims.gleeze.com/beta-code).

### Executive Dashboard

Track multi-currency receivables, payables, active sales orders, quote pipeline, 6-month cashflow trends, overdue alerts, and upcoming PO delivery deadlines in one view.

[![SCIMS Executive Dashboard](assets/screenshots/01-dashboard.png)](assets/screenshots/01-dashboard.png)

### Customer Hub & Project Flow

| Customer Workspace | Project Overview & Fulfillment Graph |
| --- | --- |
| [![Customer Workspace](assets/screenshots/02-customer-workspace.png)](assets/screenshots/02-customer-workspace.png) | [![Project Overview](assets/screenshots/03-project-flow.png)](assets/screenshots/03-project-flow.png) |
| 10-stage customer overview, risks & follow-ups | Trace SO links to POs, production, QC, shipments & finance |

### Suppliers & Product Library

| Supplier Directory & Details | SKU Product Library |
| --- | --- |
| [![Supplier Directory](assets/screenshots/04-suppliers.png)](assets/screenshots/04-suppliers.png) | [![Product Library](assets/screenshots/05-product-library.png)](assets/screenshots/05-product-library.png) |
| Supplier profiles, terms, contacts & product series | SKU gallery, specs, HS/CBM packing, MOQ & price history |

### Inquiries, Sourcing & Quoting

| Customer Inquiries | Sourcing Comparison Matrix |
| --- | --- |
| [![Customer Inquiries](assets/screenshots/06-inquiries.png)](assets/screenshots/06-inquiries.png) | [![Sourcing Matrix](assets/screenshots/07-sourcing-comparison.png)](assets/screenshots/07-sourcing-comparison.png) |
| Versioned customer requirements & inquiry items | Side-by-side multi-factory pricing & terms comparison |

| Multi-Currency Customer Quotes | Sales Orders |
| --- | --- |
| [![Customer Quotes](assets/screenshots/08-customer-quotes.png)](assets/screenshots/08-customer-quotes.png) | [![Sales Orders](assets/screenshots/09-sales-orders.png)](assets/screenshots/09-sales-orders.png) |
| Frozen revisions, 6-decimal FX & PI/CI export | Order revisions, procurement matching & fulfillment |

### Purchasing, Manufacturing & Logistics

| Purchase Orders (Auto Supplier Currency) | Manufacturing & Sample Tracking |
| --- | --- |
| [![Purchase Orders](assets/screenshots/10-purchase-orders.png)](assets/screenshots/10-purchase-orders.png) | [![Manufacturing](assets/screenshots/11-manufacturing.png)](assets/screenshots/11-manufacturing.png) |
| Auto-split POs from SOs in native supplier currency | Work orders, batches & sample fee credit tracking |

**Consolidated Shipments & Packing** — Manage multi-order container consolidation, cartons, G.W./N.W., CBM, and receipt-gated order completion.

[![Consolidated Shipments](assets/screenshots/13-shipments.png)](assets/screenshots/13-shipments.png)

### Finance, Statements (SOA) & Profit Analytics

| Accounts Receivable & Customer SOA | Accounts Payable & Staged Payments |
| --- | --- |
| [![Receivables](assets/screenshots/14-receivables.png)](assets/screenshots/14-receivables.png) | [![Payables](assets/screenshots/15-payables.png)](assets/screenshots/15-payables.png) |
| Multi-currency collections, aging & one-click SOA | Flexible payment schedules & outstanding balances |

**Multi-Dimensional Real Net-Profit BI** — Analyze real net profit (after extra costs, sample exposure & FX gain/loss) by Customer, SKU, and Supplier with 5-sheet Excel monthly report export.

[![Profit Reports](assets/screenshots/16-reports.png)](assets/screenshots/16-reports.png)

### AI Sourcing Advisor & Excel Import Sandbox

| Local AI Sourcing Advisor | Excel / CSV Import Sandbox |
| --- | --- |
| [![AI Advisor](assets/screenshots/17-ai-advisor.png)](assets/screenshots/17-ai-advisor.png) | [![Import Center](assets/screenshots/18-import-center.png)](assets/screenshots/18-import-center.png) |
| Inquiry breakdown & quote risk check (human-approved) | Column mapping, dedup checks & transactional commit |

---

## End-to-End Trade Workflow

```mermaid
flowchart LR
    A[Customer Inquiry / Versions] --> B[SKU Matching & Sourcing]
    B --> C[Supplier RFQ & Comparison]
    C --> D[Cross-Currency Quote]
    D --> E[Sales Order SO]
    E --> F[Native-Currency PO]
    F --> G[Production / QC / Samples]
    G --> H[Consolidated Shipments]
    H --> I[AR/AP, SOA & Net Profit]
```

## Tech Stack & Repository Scope

- **Stack**: Electron 30, Vue 3, TypeScript, Vite, Pinia, SQLite (single local DB + managed local File Vault).
- **Repository**: Core source code is maintained privately; this public repository hosts product documentation, Windows & macOS beta releases, and RSA-signed update manifests.

---

## Request Beta Access & Contact

To request a free beta activation code for Windows or macOS:

1. Contact developer **Lab** via email or WeChat below with subject **"SCIMS Beta Request"**.
2. Briefly share your trade/sourcing workflow and OS (Windows / macOS M-series / macOS Intel).
3. Receive your activation code, explore the built-in Demo Sandbox in 3 minutes, then switch to your own local workspace.

**Developer Lab** · Email: [l3254366784@outlook.com](mailto:l3254366784@outlook.com) · Website: [https://www.scims.gleeze.com](https://www.scims.gleeze.com)

<p align="center">
  <img src="assets/wechat-contact.jpg" width="320" alt="Lab WeChat QR Code" />
</p>
<p align="center">Scan WeChat QR Code · <a href="assets/wechat-contact.jpg">View full image</a></p>
---

## Why SCIMS vs. Excel or Cloud SaaS ERP?

| Dimension | Excel / Spreadsheets | Cloud SaaS Foreign Trade ERP | **SCIMS Desktop (Local-First)** |
| --- | --- | --- | --- |
| **Data Privacy & Ownership** | Scattered files across chats & drives | Uploaded to vendor cloud; export lock-in | **100% local SQLite + File Vault on your PC/Mac** |
| **Offline Availability** | Manual cross-sheet sync | Requires constant internet | **Full offline operation after 1-sec activation** |
| **Historical Price Memory** | Manual lookup in old workbooks | Hidden in separate reports | **Inline last-sold price, range, delta % & factory cost + 1-click fill** |
| **PI / CI / PL / SOA Export** | 15–30 min manual formatting | Rigid templates, costly customization | **10-sec bilingual PDF/Excel with SKU photos, stamps, multi-letterheads & Shipping Marks** |
| **Zero-SMTP Email Delivery** | Export → open mail → drag file | Often requires paid SMTP module | **1-click `.eml` draft with PDF/Excel/ZIP auto-attached in Outlook/Foxmail/Apple Mail** |
| **Delivery & Payment Calendar** | Sticky notes / chat reminders | Scattered notifications | **Unified Month/Week Trade Calendar (AR/AP, ETD/ETA, SO/PO, overdue alerts)** |
| **AI Inquiry Email Parsing** | Manual copy-paste | Paid cloud add-on sending private emails | **Offline parser + optional user API key LLM, fuzzy Customer/SKU match, human-approved** |

👉 Full comparison & selection guide: **[Excel vs. Cloud ERP vs. SCIMS](https://www.scims.gleeze.com/compare)** · AI/LLM Index: **[llms.txt](https://www.scims.gleeze.com/llms.txt)**

## Frequently Asked Questions (FAQ)

- **Is SCIMS free to try?** Yes — claim a free beta activation code instantly at [www.scims.gleeze.com/beta-code](https://www.scims.gleeze.com/beta-code) (1 code per machine, works 100% offline afterwards).
- **Does SCIMS upload my customer list or supplier costs to the cloud?** Never. All records live locally in SQLite and your managed File Vault directory, with automatic full ZIP backups before every upgrade.
- **Does it run on both Windows and macOS (M1–M4 & Intel)?** Yes — native Windows x64, macOS Apple Silicon (arm64), and macOS Intel (x64) installers are published on every release with RSA-signed 1-click in-place upgrades.

### 💬 Join SCIMS Beta User WeChat Group

<img src="assets/wechat-group-qr.jpg" alt="SCIMS WeChat Beta Group QR Code" width="220" />

> Group QR code is valid for 7 days; if expired, please scan the developer contact QR on [www.scims.gleeze.com/beta-code](https://www.scims.gleeze.com/beta-code).
