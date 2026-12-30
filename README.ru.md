<p align="center">
  <img src="assets/app-icon.png" width="76" alt="SCIMS Логотип" />
</p>

<h1 align="center">SCIMS · Локальная система управления поставщиками, клиентами и ВЭД</h1>

<p align="center">
  <strong>Автономное десктопное рабочее пространство для международной торговли, закупок, мультивалютных КП, отгрузок и расчёта реальной чистой прибыли</strong><br/>
  <sub>Local-First Desktop Workspace for International Trade, Sourcing &amp; Supply Chain Teams</sub>
</p>

<p align="center">
  <a href="./README.md"><strong>English</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.zh-CN.md"><strong>简体中文</strong></a>
  &nbsp;|&nbsp;
  <strong>🌐 Русский</strong>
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
  <a href="#запросить-доступ-и-контакты"><img src="https://img.shields.io/badge/Beta%20Access-%D0%91%D0%B5%D1%81%D0%BF%D0%BB%D0%B0%D1%82%D0%BD%D0%BE%D0%B5%20%D0%BF%D1%80%D0%B8%D0%B3%D0%BB%D0%B0%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-d97706?style=flat-square" alt="Beta Access" /></a>
</p>

<p align="center">
  <a href="https://www.scims.gleeze.com"><strong>🌐 Официальный сайт</strong></a>
  &nbsp;·&nbsp;
  <a href="#скачать-установить-и-обновить"><strong>⬇ Скачать (Windows и macOS)</strong></a>
  &nbsp;·&nbsp;
  <a href="#запросить-доступ-и-контакты"><strong>Получить бета-код бесплатно</strong></a>
  &nbsp;·&nbsp;
  <a href="#скриншоты-интерфейса">Скриншоты</a>
  &nbsp;·&nbsp;
  <a href="#сквозной-бизнес-процесс">Бизнес-процесс</a>
</p>

---

## Что такое SCIMS за 30 секунд?

**SCIMS** — это **полностью локальное десктопное приложение (Electron + SQLite)** для **участников ВЭД, импортёров, экспортёров, байеров и торговых компаний**. Вместо 18 разрозненных таблиц Excel, переписок в мессенджерах и папок с инвойсами вся цепочка сделок хранится и управляется на вашем компьютере:

| Повседневная боль в ВЭД и закупках | Как решает SCIMS |
| --- | --- |
| **Десятки файлов Excel и потерянная история цен** | Сквозная прослеживаемость: Запрос клиента → Матрица сравнения поставщиков → Мультивалютное КП → Заказ клиента (SO) → Заказ поставщику (PO) → Сборная отгрузка → Взаиморасчёты → Рекламации |
| **Опасения загружать базу клиентов и цены фабрик в облачные ERP** | **100% локальная база SQLite + локальное хранилище файлов**, полная работа офлайн, резервные ZIP-копии в 1 клик и по расписанию |
| **Ошибки курсов при закупке в CNY и продаже в USD/EUR** | Построчная **фиксация курса до 6 знаков** в КП; заказы поставщикам автоматически наследуют валюту и цену фабрики; запрет закрытия заказа до полной приёмки товара |
| **Долгое оформление PI / CI / PL / актов сверки (SOA)** | Экспорт PDF и Excel на 1–2 языках с **фотографиями SKU**, логотипом/печатью компании, реквизитами под нужную валюту и **выгрузкой пакета документов ZIP (`PI+SO+CI+PL`) в 1 клик** |
| **Непонятно, какая реальная прибыль после фрахта и курсовых разниц** | **График денежного потока за 6 месяцев** + многомерная аналитика чистой прибыли (по клиентам, SKU и поставщикам) с учётом допрасходов, образцов и реализованных курсовых разниц |
| **Сложно тестировать пустую систему** | Встроенная **демо-песочница** (готовые сделки в USD и EUR, отгрузки, платежи и фото SKU) + пошаговое руководство |

---

## Скачать, установить и обновить

### Актуальная бета-версия: `v1.4.0-beta.1` (2026-12-30)

| Платформа | Прямая ссылка на установщик | Размер | Особенности |
| --- | --- | --- | --- |
| **Windows 10 / 11 (x64)** | [Supplier-Customer-Management-System-Beta-Setup-1.4.0-beta.1.exe](https://github.com/kmm331752-ai/scims-trade-erp/releases/download/v1.4.0-beta.1/Supplier-Customer-Management-System-Beta-Setup-1.4.0-beta.1.exe) | 142.4 MB | Автоярлык на рабочем столе + фоновая загрузка и обновление в 1 клик |
| **macOS Apple Silicon (M1–M4)** | [Supplier-Customer-Management-System-Beta-1.4.0-beta.1-arm64.dmg](https://github.com/kmm331752-ai/scims-trade-erp/releases/download/v1.4.0-beta.1/Supplier-Customer-Management-System-Beta-1.4.0-beta.1-arm64.dmg) | 175.1 MB | Нативный `arm64` DMG с ad-hoc подписью + проверка обновлений RSA/SHA-512 |
| **macOS Intel (x64)** | [Supplier-Customer-Management-System-Beta-1.4.0-beta.1-x64.dmg](https://github.com/kmm331752-ai/scims-trade-erp/releases/download/v1.4.0-beta.1/Supplier-Customer-Management-System-Beta-1.4.0-beta.1-x64.dmg) | 181.7 MB | Нативный `x64` DMG с ad-hoc подписью + проверка обновлений RSA/SHA-512 |

- **SHA-256 (Windows EXE)**: `33399a1cf70409307e17d22971f72954088fa41bab6b48375db3099424db1b67`
- **SHA-256 (macOS arm64)**: `c950b9cbb12c982c3e07166097340052620285435b08604b0e5c35ae4d154729`
- **SHA-256 (macOS x64)**: `1fed9868c1e914e5682d293a8338e73368a2ac9792ac652c2538cefee783d01e`
- **Схема базы данных**: `v30` (обновление без потери данных)
- **Все релизы**: [GitHub Releases](https://github.com/kmm331752-ai/scims-trade-erp/releases)

### Новое в `v1.4.0-beta.1`

- **Умный импорт прайсов фабрик**: вставьте текст из WeChat/почты или загрузите `.xlsx/.csv/.pdf` — автоподбор поставщика и SKU, цен, MOQ и сроков с обязательной проверкой перед сохранением.
- **Автосверка банковских TT-платёжек и коносаментов (B/L)**: извлечение суммы, валюты и комиссии банка-посредника (автозапись в допрасходы заказа), а также судна, рейса, номера B/L, контейнера и ETD/ETA с архивацией в файловое хранилище.
- **Ступенчатые цены MOQ и визуальный PDF-каталог**: многоуровневые цены по объёму заказа с подстановкой в 1 клик и экспорт многостраничного PDF-каталога A4 (обложка + QR + сетка фото SKU 2×2 + таблица MOQ).
- **Защита от конфликтов WebDAV-синхронизации между ПК**: проверка версии `scims-sync-manifest.json` перед загрузкой зашифрованной копии предотвращает случайную перезапись данных.
- **Оптимизация запуска и интерактивная карта знаний**: облегчённая загрузка интерфейса и встроенная ссылка на двуязычный граф-справочник [www.scims.gleeze.com/guide](https://www.scims.gleeze.com/guide).

### Первый запуск (бета-сборки без платных коммерческих сертификатов)

- **Windows (SmartScreen)**: сверьте SHA-256 и нажмите **«Подробнее» → «Выполнить в любом случае»**.
- **macOS (Gatekeeper)**: перетащите **`供应商客户信息管理系统.app`** из DMG в папку **«Программы» (Applications)**. При первом запуске, если система сообщает о неподтверждённом разработчике, выполните один раз в **Терминале**:
  ```bash
  xattr -cr "/Applications/供应商客户信息管理系统.app"
  ```
  (Либо откройте **Системные настройки → Конфиденциальность и безопасность → Подтвердить вход / Открыть всё равно**.)
- Перед каждым обновлением автоматически создаётся полная ZIP-резервная копия рабочей базы (`update-backups`).

---

## Скриншоты интерфейса

### ✨ Новые скриншоты v1.4.0-beta.1 (Прайсы фабрик · TT-платёжки · PDF-каталог · WebDAV)

| Умный импорт прайсов фабрик (WeChat / Excel / PDF) | Автосверка TT-платёжек и автовыделение комиссии банка |
| --- | --- |
| [![Умный импорт прайсов фабрик](assets/screenshots/24-factory-quote-intake.png)](assets/screenshots/24-factory-quote-intake.png) | [![Автосверка TT-платёжек](assets/screenshots/25-tt-bank-slip-reconcile.png)](assets/screenshots/25-tt-bank-slip-reconcile.png) |
| Автоподбор поставщика, SKU, цен, MOQ и сроков с проверкой перед сохранением | Извлечение суммы, референса и банковской комиссии с записью в расходы заказа |

| Ступенчатые цены MOQ и визуальный PDF-каталог A4 | WebDAV AES-256-GCM + защита от конфликтов между ПК |
| --- | --- |
| [![Визуальный PDF-каталог A4](assets/screenshots/26-moq-pdf-brochure.png)](assets/screenshots/26-moq-pdf-brochure.png) | [![Защита от конфликтов WebDAV](assets/screenshots/23-webdav-encrypted-backup.png)](assets/screenshots/23-webdav-encrypted-backup.png) |
| Предпросмотр брошюры A4 с QR-кодом, фото SKU 2×2, HS/CBM и таблицей MOQ | Проверка ревизии перед загрузкой предотвращает перезапись между компьютерами |

Реальные скриншоты десктопного приложения (встроенная демо-база). Нажмите на любое изображение для просмотра в полном размере.

[![Панель руководителя SCIMS](assets/screenshots/01-dashboard.png)

| Mobile Calendar Sync | Container Optimizer | Template Studio | WebDAV AES-256 |
| --- | --- | --- | --- |
| ![Calendar](assets/screenshots/20-phone-calendar-subscribe.png) | ![Container](assets/screenshots/21-container-load-calculator.png) | ![Studio](assets/screenshots/22-document-template-studio.png) | ![WebDAV](assets/screenshots/23-webdav-encrypted-backup.png) |
](assets/screenshots/01-dashboard.png)

| Карточка клиента и сделки | Граф связей заказа и поставок |
| --- | --- |
| [![Клиенты](assets/screenshots/02-customer-workspace.png)](assets/screenshots/02-customer-workspace.png) | [![Граф проекта](assets/screenshots/03-project-flow.png)](assets/screenshots/03-project-flow.png) |

| Каталог SKU с упаковкой и HS | Матрица сравнения поставщиков |
| --- | --- |
| [![Библиотека товаров](assets/screenshots/05-product-library.png)](assets/screenshots/05-product-library.png) | [![Сравнение цен](assets/screenshots/07-sourcing-comparison.png)](assets/screenshots/07-sourcing-comparison.png) |

| Мультивалютные КП и документы | Сборные отгрузки и контейнеры |
| --- | --- |
| [![КП клиентам](assets/screenshots/08-customer-quotes.png)](assets/screenshots/08-customer-quotes.png) | [![Отгрузки](assets/screenshots/13-shipments.png)](assets/screenshots/13-shipments.png) |

| Дебиторка и акт сверки (SOA) | Аналитика реальной чистой прибыли |
| --- | --- |
| [![Дебиторка](assets/screenshots/14-receivables.png)](assets/screenshots/14-receivables.png) | [![Отчёты по прибыли](assets/screenshots/16-reports.png)](assets/screenshots/16-reports.png) |

---

## Сквозной бизнес-процесс

```mermaid
flowchart LR
    A[Запрос клиента / Версии] --> B[Подбор SKU и фабрик]
    B --> C[RFQ и сравнение цен]
    C --> D[Мультивалютное КП]
    D --> E[Заказ клиента SO]
    E --> F[Заказ поставщику PO]
    F --> G[Производство / ОТК / Образцы]
    G --> H[Сборная отгрузка / Контейнер]
    H --> I[Взаиморасчёты / SOA / Чистая прибыль]
```

---

## Запросить доступ и контакты

Бесплатное закрытое бета-тестирование открыто для Windows и macOS (1 код на 1 устройство, после первичной активации программа работает офлайн):

- **Разработчик Lab** · Email: [l3254366784@outlook.com](mailto:l3254366784@outlook.com) · Сайт: [https://www.scims.gleeze.com](https://www.scims.gleeze.com)
- Укажите в письме тему **«SCIMS Beta Request»**, вашу ОС (Windows / macOS M / Intel) и кратко опишите ваши задачи в ВЭД или закупках.

<p align="center">
  <img src="assets/wechat-contact.jpg" width="320" alt="WeChat QR-код Lab" />
</p>
<p align="center">WeChat QR-код · <a href="assets/wechat-contact.jpg">Открыть оригинал</a></p>

### 💬 Чат бета-пользователей SCIMS в WeChat

<img src="assets/wechat-group-qr.jpg" alt="QR-код группы SCIMS в WeChat" width="220" />
