# HPG SFE - Daily Sales Generator (G2)

A standalone, high-performance web application designed for pharmaceutical commercial operations to consolidate, harmonize, and analyze daily sales figures across diverse distributors into unified, audit-ready reports and multi-sheet Excel workbooks.

---

## 📌 Overview & Purpose

Pharmaceutical companies frequently receive disparate sales files from various distributors (such as **EGYD**, **IBNSINA**, **Sofico**, **POS / Overseas**, and **Direct HPG**). Each distributor uses its own file layout, sheet naming, column headers, item codes, and quantity formats.

**HPG SFE Daily Sales Generator (G2)** solves this by:
1. **Unifying Disparate Data**: Ingesting flat files, multi-sheet workbooks, and pivot/matrix formats into a standard canonical data schema.
2. **Harmonizing Product Catalogs**: Utilizing multi-tier matching (Distributor Item Code, Exact Name, Normalized Name, and Fuzzy Word Overlap) against a master mapping file.
3. **Accurately Handling Sales Returns**: Parsing accounting negative quantities (`-50`, `(50)`, `50-`, `−50`) without dropping or ignoring return records.
4. **Distinguishing Tender vs. Non-Tender**: Automatically classifying sales channels (e.g. UPA tender sales vs. private market / retail).
5. **Producing Multi-Tab Executive Excel Deliverables**: Generating comprehensive workbooks with dynamic per-line tabs, summary matrix sheets, grand total rows, and summary KPI columns.

---

## 🚀 Key Features

### 1. Robust Matching Engine
- **Multi-Tier Product Matching Hierarchy**:
  1. **Item Code Lookup**: Distributor-specific code match (primary), followed by global code lookup.
  2. **Exact Name Match**: Distributor-specific exact string match.
  3. **Normalized Name Match**: Cleans punctuation, bracketed annotations, extra spaces, and case differences.
  4. **Fuzzy Match (Word Overlap)**: Calculates word-level overlap with length-ratio weighting (threshold $\ge 0.6$) for slight spelling deviations.
- **Match Diagnostics**: Real-time display of match confidence breakdown (Code, Exact, Normalized, Fuzzy, and Unmatched).
- **Unmatched Item Tracking**: Dedicated logging and export of unmatched SKUs and row counts to assist in mapping catalog maintenance.

### 2. Comprehensive Return & Negative Quantity Handling
- Supports ERP & accounting formats:
  - Parentheses notation: `(1,250.00)` $\rightarrow `-1250`$
  - Trailing minus notation: `1,250.00-` $\rightarrow `-1250`$
  - Leading minus and Unicode minus: `−1250` or `-1250` $\rightarrow `-1250`$
  - Strips commas and currency artifacts.
- Accurately nets returns against gross sales volume and value across summary views and exports.

### 3. Dedicated Distributor Ingestion Profiles
Pre-configured slot mappings with smart header detection:
- **EGYD (EgyDrug)**: Supports sheets such as *Branches Sales*, *Pharmacy Sales*, *Branch Sales Return*. Detects Public Hospital customer types for tender tagging.
- **IBNSINA (Slots 1 & 2)**: Supports dual-file uploads with automated column detection and `TN` / `(UPA)` tender pattern identification.
- **Sofico**: Detects `NET SALES`, `OLDITEM`, and classifies `UPA بيع مناقصات` tender transactions.
- **Pharma POS (Overseas)**: Handles matrix / pivot-table formats with unpivoting of branch columns.
- **Direct HPG**: Direct sales channel processing with governorate and line mapping.

### 4. Advanced Excel Export
Exports a fully formatted `.xlsx` workbook containing:
- **Summary by Line** *(Executive View)*: Line-by-line breakdown across distributors, with `Grand Total Qty`, `Grand Total Value`, and `% of Total Value`.
- **Summary by Line & Product** *(Matrix View)*: Product-level matrix with distributor unit breakdown, `Price`, `Grand Total Value`, and `% Share`.
- **Per-Line Tabs** (`[Line] - Detail` & `[Line] - Summary`): Dedicated audit and summary tabs per product line.
- **Consolidated Detail**: Complete unified line-item ledger with distributor, branch, original product name, unified name, sales type, quantity, price, and match type.
- **Unmatched Items**: Aggregated table of items requiring master catalog addition.
- **Match Statistics**: Data hygiene statistics and match rate percentages per distributor.
- **Formulas & Layout**: Excel number formatting (`#,##0` for quantities/values, `#,##0.00` for prices), freeze panes, and dynamic autofilters enclosing grand total rows.

### 5. Interactive UI / UX
- **Glassmorphism Theme**: Clean, responsive dashboard built with Tailwind CSS.
- **Zero-Latency In-Browser Processing**: Runs inside an inline **Web Worker** via Blob URL so that the main UI never freezes during large file processing.
- **Local Persistence**: Uses `localforage` (IndexedDB) to securely cache master mappings locally across browser sessions.
- **Interactive Data Table**: Real-time debounced search, line filters, branch filters, column sorting, and 1-click clipboard TSV copy for quick pasting into spreadsheets or emails.

---

## 🛠 Tech Stack & Architecture

- **Architecture**: Single-file, client-side web application (No backend server or external database required).
- **Core Engine**: HTML5, Vanilla JavaScript (ES6+), Web Workers API.
- **UI Framework**: React 18 (UMD) & Babel Standalone.
- **Styling**: Tailwind CSS CDN with custom CSS animations and glassmorphism styling.
- **Spreadsheet Processing**: SheetJS (`xlsx.full.min.js`).
- **Client Storage**: `localforage` (IndexedDB).

---

## 📁 File Structure

```text
Daily G2/
├── Daily sales Generator G2.html   # Complete standalone web application
└── README.md                       # Project documentation
```

---

## 🚦 How to Run & Use

### Prerequisites
- Any modern web browser (Google Chrome, Microsoft Edge, Mozilla Firefox, or Safari).
- An active internet connection on initial load to load library CDNs (React, Tailwind, SheetJS, LocalForage).

### Quick Start
1. Double-click or open `Daily sales Generator G2.html` directly in your browser (or serve it via any static HTTP server such as `npx serve` or Python `http.server`).
2. **Step 1: Master Mapping**:
   - Upload your master mapping file (`.xlsx` or `.csv`). The file should define `distributorName`, `itemName`, `unifiedName`, `line`, `distributorItemId` (or `itemCode`), and `price`.
   - The mapping is indexed and saved to browser storage for subsequent sessions.
3. **Step 2: Upload Distributor Files**:
   - Drag and drop or browse distributor sales reports into their respective cards (**EGY**, **Pharma POS**, **Sofico**, **IbnSina 1 & 2**, **Direct**).
4. **Step 3: Generate Consolidated Report**:
   - Click **Generate Report**. The inline Web Worker will parse all sheets, normalize data, execute multi-tier matching, and aggregate sales figures.
5. **Step 4: Explore & Export**:
   - Review KPI summary cards (Total Quantity, Total Value, Matched Items, Match Rate).
   - Filter by product line, branch, or search term.
   - Click **Export to Excel** to download the comprehensive `.xlsx` report.

---

## 📋 Master Mapping File Guidelines

For optimal matching accuracy, your master mapping sheet should include the following columns (headers are auto-detected case-insensitively):

| Field | Description | Example |
| :--- | :--- | :--- |
| `Distributor` / `distributorName` | Distributor name identifier | `IBNSINA`, `EGYD`, `Sofico` |
| `Item Code` / `distributorItemId` | Distributor's internal SKU code | `10243` |
| `Item Name` / `itemName` | Exact item description used by distributor | `PANADOL EXTRA TAB 24S` |
| `Unified Name` / `unifiedName` | Standardized internal product name | `Panadol Extra 24 Tab` |
| `Line` / `line` | Commercial business unit or product line | `OTC`, `Cardio`, `Derma` |
| `Price` / `price` | Official unit selling price | `45.00` |
| `Multiplier` / `multiplier` | Packaging conversion factor *(optional, default 1)* | `1` |

---

## 🔒 Privacy & Data Security

- **100% Client-Side**: All file parsing, matching algorithms, calculations, and Excel exports occur locally within your browser sandbox.
- **No Data Uploads**: No proprietary commercial sales records or client data are sent over the network to any external server.
