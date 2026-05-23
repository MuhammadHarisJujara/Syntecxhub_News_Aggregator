# 📰 News Aggregator CLI

> Python Internship Project @ [Syntecxhub](https://syntecxhub.com)

A command-line tool that fetches live headlines from **NewsAPI**, stores them in a local **SQLite** database with automatic deduplication, and exports results to **CSV**, **Excel**, or **JSON** — all controllable via clean CLI filters.

---

## ✨ Features

| Feature | Detail |
|---|---|
| 🌐 Multi-source Fetch | NewsAPI `/everything` & `/top-headlines` |
| 🔍 CLI Filters | `--source`, `--keyword`, `--from`, `--to`, `--limit` |
| 🗄️ SQLite Storage | Auto schema creation, persistent storage |
| 🔄 Deduplication | SHA-256 hash of title + URL — no duplicate entries |
| 📤 Export Formats | CSV, Excel (styled), JSON |
| 🧪 Demo Mode | Test without an API key |

---

## 🛠️ Tech Stack

- **Python 3.10+**
- `requests` — API calls
- `sqlite3` — local database (built-in)
- `argparse` — CLI interface (built-in)
- `pandas` — data handling & CSV export
- `openpyxl` — styled Excel export

---

## ⚙️ Installation

```bash
# Clone the repo
git clone https://github.com/YourUsername/Syntecxhub_News_Aggregator.git
cd Syntecxhub_News_Aggregator

# Install dependencies
pip install requests pandas openpyxl
```

Get a **free API key** at 👉 [https://newsapi.org](https://newsapi.org)

---

## 🚀 Usage

### 1. Fetch Articles

```bash
# Basic fetch with API key
python news_aggregator.py fetch --api-key YOUR_KEY

# Filter by keyword and sources
python news_aggregator.py fetch --api-key YOUR_KEY --keyword "AI" --sources bbc-news,techcrunch

# Fetch with date range
python news_aggregator.py fetch --api-key YOUR_KEY --from 2025-05-01 --to 2025-05-20 --limit 50

# Top headlines mode
python news_aggregator.py fetch --api-key YOUR_KEY --headlines

# No API key? Run demo mode
python news_aggregator.py fetch --demo
```

### 2. List & Filter Stored Articles

```bash
# Show all recent articles
python news_aggregator.py list

# Filter by source name (partial match)
python news_aggregator.py list --source BBC

# Filter by keyword
python news_aggregator.py list --keyword python --limit 10

# Filter by date range
python news_aggregator.py list --from 2025-05-01 --to 2025-05-23
```

### 3. Export

```bash
# Export to CSV
python news_aggregator.py export --format csv --output headlines.csv

# Export to Excel (with styled headers)
python news_aggregator.py export --format excel --output headlines.xlsx

# Export to JSON
python news_aggregator.py export --format json --output headlines.json

# Export with filters applied
python news_aggregator.py export --format excel --keyword AI --output ai_news.xlsx
```

---

## 🗂️ Project Structure

```
Syntecxhub_News_Aggregator/
│
├── news_aggregator.py     # Main CLI application
├── news.db                # SQLite database (auto-created on first run)
├── README.md
│
└── sample exports/
    ├── news_export.csv
    ├── news_export.xlsx
    └── news_export.json
```

### Code Architecture

```
news_aggregator.py
├── init_db()                 → SQLite schema setup
├── article_hash()            → deduplication fingerprint
├── save_articles()           → insert with duplicate check
├── fetch_newsapi()           → /everything endpoint
├── fetch_top_headlines()     → /top-headlines endpoint
├── fetch_mock_articles()     → built-in demo data
├── query_articles()          → filtered SELECT query
├── export_csv/excel/json()   → output formatters
└── main() + argparse         → CLI commands & flags
```

---

## 📋 CLI Reference

```
python news_aggregator.py <command> [options]

Commands:
  fetch     Fetch and store new articles
  list      Query and display stored articles
  export    Export stored articles

Common Options:
  --source      Filter by source name (partial match)
  --keyword     Filter by keyword in title/description
  --from        Start date (YYYY-MM-DD)
  --to          End date (YYYY-MM-DD)
  --limit       Max number of results
  --db          Custom SQLite file path (default: news.db)
```

---

## 🙋 Author

Made with ❤️ during Python Development Internship at **Syntecxhub**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://linkedin.com/in/YourProfile)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/YourUsername)
