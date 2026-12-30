<p align="center">
  <img src="assets/app-icon.png" width="76" alt="SCIMS Logo" />
</p>

<h1 align="center">SCIMS · Lokale Desktop-Plattform für Außenhandel, Einkauf &amp; Lieferantenmanagement</h1>

<p align="center">
  <strong>Offline-fähiger Desktop-Arbeitsplatz für Exporteure, Importeure &amp; Beschaffungsteams: Mehrwährungs-Angebote, Bestellungen, Sammelsendungen &amp; echte Nettomargen-Analyse</strong><br/>
  <sub>Local-First Desktop Workspace for International Trade, Sourcing &amp; Supply Chain Teams</sub>
</p>

<p align="center">
  <a href="./README.md"><strong>English</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.zh-CN.md"><strong>简体中文</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.ru.md"><strong>Русский</strong></a>
  &nbsp;|&nbsp;
  <a href="./README.es.md"><strong>Español</strong></a>
  &nbsp;|&nbsp;
  <strong>🌐 Deutsch</strong>
</p>

<p align="center">
  <a href="https://github.com/kmm331752-ai/scims-trade-erp/releases/tag/v1.4.0-beta.1"><img src="https://img.shields.io/badge/Latest-v1.4.0--beta.1-2563eb?style=flat-square" alt="Latest Release v1.4.0-beta.1" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20(M1--M4%20%2F%20Intel)-0f172a?style=flat-square" alt="Windows and macOS" />
  <img src="https://img.shields.io/badge/Storage-Local%20SQLite%20%7C%20Offline--First-059669?style=flat-square" alt="Local SQLite Offline First" />
  <img src="https://img.shields.io/badge/Database%20Schema-v30-475569?style=flat-square" alt="Schema v30" />
  <a href="#beta-zugang-anfragen--kontakt"><img src="https://img.shields.io/badge/Beta%20Access-Kostenlose%20Einladung-d97706?style=flat-square" alt="Beta Access" /></a>
</p>

<p align="center">
  <a href="https://www.scims.gleeze.com"><strong>🌐 Offizielle Website</strong></a>
  &nbsp;·&nbsp;
  <a href="#download-installation--updates"><strong>⬇ Download (Windows &amp; macOS)</strong></a>
  &nbsp;·&nbsp;
  <a href="#beta-zugang-anfragen--kontakt"><strong>Beta-Code anfragen</strong></a>
  &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#durchgängiger-geschäftsprozess">Workflow</a>
</p>

---

## Was ist SCIMS? (Überblick in 30 Sekunden)

**SCIMS** ist eine **100 % lokale Desktop-Anwendung (Electron + SQLite)** für **Außenhandelsunternehmen, Importeure, Einkaufsagenturen und Beschaffungsteams**. Statt 18 unverbundener Excel-Tabellen, Chatverläufe und E-Mail-Ordner vereint SCIMS Ihre gesamte Handels- und Lieferkette lokal auf Ihrem eigenen Rechner:

| Typische Herausforderung im Außenhandel | Lösung mit SCIMS |
| --- | --- |
| **Verstreute Excel-Listen & verlorene Preishistorie** | Durchgängige Rückverfolgbarkeit: Kundenanfrage → Lieferanten-Vergleichsmatrix → Mehrwährungs-Angebot → Kundenauftrag (SO) → Bestellung (PO) → Sammelsendung → Zahlungen → Reklamationen |
| **Keine sensiblen Kunden- & Einkaufspreise in einer Cloud-ERP** | **100 % lokale SQLite-Datenbank + lokaler Dateitresors**, komplett offline nutzbar, inklusive 1-Klick- und automatischem ZIP-Vollbackup |
| **Wechselkursfehler bei Einkauf in CNY und Angebot in EUR/USD** | Zeilenweise **Wechselkurs-Snapshots mit 6 Nachkommastellen**; Bestellungen übernehmen automatisch die Originalwährung des Lieferanten; Abschluss-Sperre bei offenen Liefermengen |
| **Zeitaufwendige PI / CI / Packlisten / Kontoauszüge (SOA)** | Zweisprachiger PDF- & Excel-Export mit **SKU-Produktbildern**, Briefkopf/Stempel, währungsabhängigen Bankdaten und **1-Klick-Dokumentenpaket als ZIP (`PI+SO+CI+PL`)** |
| **Unklare echte Nettomarge nach Fracht, Nebenkosten & Kursdifferenzen** | **6-Monats-Cashflow-Trend** im Dashboard + mehrdimensionale Gewinnanalyse (nach Kunde, SKU, Lieferant) inklusive Zusatzkosten, Musterkosten & realisierter Wechselkursdifferenzen |
| **Hürde beim Einstieg mit leerer Datenbank** | Integrierte **Demo-Sandbox** (komplette USD- & EUR-Aufträge, Sendungen, offene Posten & SKU-Bilder) zum risikofreien Testen in 3 Minuten |

---

## Download, Installation & Updates

### Aktuelle Beta-Version: `v1.4.0-beta.1` (2026-12-30)

| Plattform | Direkter Download | Größe | Hinweise |
| --- | --- | --- | --- |
| **Windows 10 / 11 (x64)** | [Supplier-Customer-Management-System-Beta-Setup-1.4.0-beta.1.exe](https://github.com/kmm331752-ai/scims-trade-erp/releases/download/v1.4.0-beta.1/Supplier-Customer-Management-System-Beta-Setup-1.4.0-beta.1.exe) | 142.4 MB | Automatische Desktop-Verknüpfung + stiller Hintergrund-Download & 1-Klick-Neustart |
| **macOS Apple Silicon (M1–M4)** | [Supplier-Customer-Management-System-Beta-1.4.0-beta.1-arm64.dmg](https://github.com/kmm331752-ai/scims-trade-erp/releases/download/v1.4.0-beta.1/Supplier-Customer-Management-System-Beta-1.4.0-beta.1-arm64.dmg) | 175.1 MB | Natives `arm64`-DMG (Ad-hoc-Signatur) + RSA/SHA-512-geprüfter Update-Download |
| **macOS Intel (x64)** | [Supplier-Customer-Management-System-Beta-1.4.0-beta.1-x64.dmg](https://github.com/kmm331752-ai/scims-trade-erp/releases/download/v1.4.0-beta.1/Supplier-Customer-Management-System-Beta-1.4.0-beta.1-x64.dmg) | 181.7 MB | Natives `x64`-DMG (Ad-hoc-Signatur) + RSA/SHA-512-geprüfter Update-Download |

- **Windows EXE SHA-256**: `33399a1cf70409307e17d22971f72954088fa41bab6b48375db3099424db1b67`
- **SHA-256 (macOS arm64)**: `c950b9cbb12c982c3e07166097340052620285435b08604b0e5c35ae4d154729`
- **SHA-256 (macOS x64)**: `1fed9868c1e914e5682d293a8338e73368a2ac9792ac652c2538cefee783d01e`
- **Datenbankschema**: `v30` (verlustfreies Upgrade ohne Migration)
- **Alle Releases**: [GitHub Releases](https://github.com/kmm331752-ai/scims-trade-erp/releases)

### Neu in `v1.4.0-beta.1`

- **Intelligenter Import von Lieferantenangeboten**: WeChat-/E-Mail-Text einfügen oder `.xlsx/.csv/.pdf` importieren — automatische Zuordnung von Lieferant & SKU, Preis, MOQ und Lieferzeit mit menschlicher Prüfung.
- **Smarter Abgleich für TT-Bankbelege & Bill of Lading (B/L)**: automatische Erfassung von Zahlungseingang und Bankgebühren (direkt als Auftragsnebenkosten verbucht) sowie Schiff, B/L-Nr., Container und ETD/ETA.
- **MOQ-Staffelpreise & visueller PDF-Produktkatalog**: mehrstufige Mengenpreise pro SKU mit 1-Klick-Übernahme und Export mehrseitiger A4-PDF-Broschüren (Deckblatt + QR-Code + 2×2-SKU-Bilder + MOQ-Tabelle).
- **WebDAV-Konfliktschutz für mehrere PCs**: prüft vor dem Upload verschlüsselter Backups die Remote-Revision in `scims-sync-manifest.json`, um versehentliches Überschreiben zu verhindern.
- **Schlankeres Bundle & interaktiver Wissensgraph**: schnellerer Start durch aufgeteilte Chunks sowie direkter Zugang zum Handbuch unter [www.scims.gleeze.com/guide](https://www.scims.gleeze.com/guide).

### Hinweis zum Erststart (Beta-Builds ohne kommerzielles Zertifikat)

- **Windows (SmartScreen)**: Prüfen Sie den SHA-256-Hash oben und wählen Sie **„Weitere Informationen“ → „Trotzdem ausführen“**.
- **macOS (Gatekeeper)**: Öffnen Sie das DMG und ziehen Sie **`供应商客户信息管理系统.app`** in den Ordner **Programme (Applications)**. Falls macOS beim ersten Start eine Sicherheitswarnung anzeigt, führen Sie einmalig im **Terminal** aus:
  ```bash
  xattr -cr "/Applications/供应商客户信息管理系统.app"
  ```
  (Alternativ unter **Systemeinstellungen → Datenschutz & Sicherheit → Dennoch öffnen**.)
- Vor jedem Update erstellt SCIMS automatisch ein vollständiges ZIP-Backup Ihres Arbeitsbereichs (`update-backups`).

---

## Screenshots

### ✨ Neue Highlights in v1.4.0-beta.1 (Werksangebote · TT-Bankbeleg · PDF-Broschüre · WebDAV)

| Intelligenter Import von Lieferantenangeboten | Smarter TT-Bankbeleg-Abgleich & Bankgebühren-Split |
| --- | --- |
| [![Import von Lieferantenangeboten](assets/screenshots/24-factory-quote-intake.png)](assets/screenshots/24-factory-quote-intake.png) | [![TT-Bankbeleg-Abgleich](assets/screenshots/25-tt-bank-slip-reconcile.png)](assets/screenshots/25-tt-bank-slip-reconcile.png) |
| Automatische Zuordnung von Lieferant, SKU, Preis, MOQ & Lieferzeit mit Prüfung | Erkennt Zahlungseingang & verbucht Bankgebühren automatisch als Nebenkosten |

| MOQ-Staffelpreise & visuelle A4-PDF-Broschüre | WebDAV AES-256-GCM + Multi-PC-Konfliktschutz |
| --- | --- |
| [![A4-PDF-Produktbroschüre](assets/screenshots/26-moq-pdf-brochure.png)](assets/screenshots/26-moq-pdf-brochure.png) | [![WebDAV Multi-PC-Konfliktschutz](assets/screenshots/23-webdav-encrypted-backup.png)](assets/screenshots/23-webdav-encrypted-backup.png) |
| Live-Vorschau mit Cover-QR, 2×2-SKU-Fotos, HS/CBM und MOQ-Staffelpreisen | Prüft Remote-Revision vor dem Upload, um versehentliches Überschreiben zu verhindern |

Echte Desktop-Aufnahmen aus der integrierten Demo-Sandbox. Klicken Sie auf ein Bild für die volle Auflösung.

[![SCIMS Executive Dashboard](assets/screenshots/01-dashboard.png)

| Mobile Calendar Sync | Container Optimizer | Template Studio | WebDAV AES-256 |
| --- | --- | --- | --- |
| ![Calendar](assets/screenshots/20-phone-calendar-subscribe.png) | ![Container](assets/screenshots/21-container-load-calculator.png) | ![Studio](assets/screenshots/22-document-template-studio.png) | ![WebDAV](assets/screenshots/23-webdav-encrypted-backup.png) |
](assets/screenshots/01-dashboard.png)

| Kunden-Arbeitsplatz | Projektfluss & Auftragsverfolgung |
| --- | --- |
| [![Kunden](assets/screenshots/02-customer-workspace.png)](assets/screenshots/02-customer-workspace.png) | [![Projektfluss](assets/screenshots/03-project-flow.png)](assets/screenshots/03-project-flow.png) |

| SKU-Produktbibliothek (HS & CBM) | Lieferanten-Vergleichsmatrix |
| --- | --- |
| [![Produktbibliothek](assets/screenshots/05-product-library.png)](assets/screenshots/05-product-library.png) | [![Vergleichsmatrix](assets/screenshots/07-sourcing-comparison.png)](assets/screenshots/07-sourcing-comparison.png) |

| Mehrwährungs-Angebote & Dokumente | Sammelsendungen & Packdaten |
| --- | --- |
| [![Angebote](assets/screenshots/08-customer-quotes.png)](assets/screenshots/08-customer-quotes.png) | [![Sendungen](assets/screenshots/13-shipments.png)](assets/screenshots/13-shipments.png) |

| Forderungen & Kontoauszug (SOA) | Echte Nettomargen-Auswertung |
| --- | --- |
| [![Forderungen](assets/screenshots/14-receivables.png)](assets/screenshots/14-receivables.png) | [![Gewinnberichte](assets/screenshots/16-reports.png)](assets/screenshots/16-reports.png) |

---

## Durchgängiger Geschäftsprozess

```mermaid
flowchart LR
    A[Kundenanfrage / Versionen] --> B[SKU-Matching & Sourcing]
    B --> C[Lieferanten-RFQ & Vergleich]
    C --> D[Mehrwährungs-Angebot]
    D --> E[Kundenauftrag SO]
    E --> F[Lieferantenbestellung PO]
    F --> G[Fertigung / QS / Muster]
    G --> H[Sammelsendung / Container]
    H --> I[Zahlungen, SOA & Nettomarge]
```

---

## Beta-Zugang anfragen & Kontakt

Die kostenlose Einladungs-Beta steht für Windows und macOS bereit (1 Code pro Gerät, danach vollständig offline nutzbar):

- **Entwickler Lab** · E-Mail: [l3254366784@outlook.com](mailto:l3254366784@outlook.com) · Website: [https://www.scims.gleeze.com](https://www.scims.gleeze.com)
- Schreiben Sie kurz mit dem Betreff **„SCIMS Beta Request“**, Ihrem Betriebssystem (Windows / macOS M / Intel) und Ihrem Handels-Workflow.

<p align="center">
  <img src="assets/wechat-contact.jpg" width="320" alt="WeChat QR-Code von Lab" />
</p>
<p align="center">WeChat QR-Code scannen · <a href="assets/wechat-contact.jpg">Originalbild anzeigen</a></p>

### 💬 SCIMS Beta-Nutzergruppe auf WeChat

<img src="assets/wechat-group-qr.jpg" alt="SCIMS WeChat-Gruppen-QR-Code" width="220" />
