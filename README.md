# ShopifyKit — Shopify Theme Showcase & Studio Editor

Complete, production-ready showcase portfolio and visual editor for high-converting Shopify store themes and e-commerce templates.

---

## 🏷️ Category Pricing

- **Basic Store Kits**: **$10** (per theme · turnkey zip & installation guide)
- **Standard Store Kits**: **$25** (per theme · 24h custom branding & delivery)
- **Premium Flagship Store Kits**: **$40** (per theme · VIP priority 1-on-1 Fiverr customization)

---

## 📁 Package Contents

- **`shopify-editor.html`**: Visual studio editor, theme customizer, template manager, and page generator.
- **`index.html`**: Basic Tier Showcase Page ($10). Features grand studio hero, dynamic offerings grid with 62 vector icons, category features box, directory table with smooth anchor scrolling, and private visitor analytics.
- **`standard.html`**: Standard Tier Showcase Page ($25).
- **`premium.html`**: Premium Flagship Showcase Page ($40).
- **`shopify-config.json`**: Studio branding, color theme, tier pricing ($10 / $25 / $40), and hero offerings configuration.
- **`shopify-templates.json`**: 30 template definitions adapted for Shopify e-commerce niches and stores.
- **`shopify-features.json`**: 30 Shopify Online Store 2.0 master features and capabilities.
- **`shopify-analytics.json`**: Private visitor analytics database.
- **`studio.py` / `studio.js`**: Zero-dependency local live studio development servers with direct disk-save and analytics APIs.
- **`start-studio.sh` / `start-studio.bat`**: One-click startup scripts for Mac/Linux and Windows.
- **`templates/`**: All 30 standalone landing page templates with live demos and desktop, tablet, and mobile device screenshots.

---

## 🚀 Quick Start

### 1. Opening Directly in Browser (No Server Needed)
- Double-click **`shopify-editor.html`** to open the studio editor.
- Double-click **`index.html`** to view the Basic tier showcase page.
- Double-click **`standard.html`** or **`premium.html`** to view the other category pages.

### 2. Running with Local Studio Server (Direct Disk Saves)
- **Mac / Linux**: Run `./start-studio.sh` or `python3 studio.py`
- **Windows**: Double-click `start-studio.bat` or run `python studio.py`
- Open your browser to `http://localhost:3000/shopify-editor.html`
- Edits in the editor automatically save directly to disk.

---

## 🔒 Private Visitor Analytics (Owner Only)

Visits are tracked silently in the background and are **completely invisible to regular public visitors**.

To view your analytics as the owner:
1. **In the Editor**: View the **`👁️ [X] Visits`** badge in the top header bar or visit **Section 7 in Tab 4 (Content & Settings)** for detailed breakdown per category page.
2. **On Live Pages**:
   - Press **`Ctrl + Shift + V`** (or **`Cmd + Shift + V`** on Mac) on any page to toggle the floating Owner Analytics HUD.
   - Or open any page with `?stats=1` (e.g. `index.html?stats=1`).
