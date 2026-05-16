# 🏠 RentalMarket AI — Intelligent Rental Listing Analysis Platform

An end-to-end data science and IR (Information Retrieval) project that scrapes, analyzes, and surfaces insights from 1,045+ real Craigslist rental listings across 9 cities worldwide — powered by TF-IDF search, machine learning price modeling, and an interactive React dashboard.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Dataset](#dataset)
- [Machine Learning](#machine-learning)
- [IR Engine](#ir-engine)
- [Ethical Considerations](#ethical-considerations)
- [Limitations & Future Work](#limitations--future-work)

---

## Overview

RentalMarket AI explores the intersection of **information retrieval**, **NLP**, and **machine learning** applied to real-world rental listing data. The project covers the full data pipeline:

1. **Web scraping** Craigslist subdomains (robots.txt verified)
2. **Data cleaning and EDA** in Jupyter/Python
3. **TF-IDF IR engine** for natural-language listing search with inverted indexing and cosine similarity ranking
4. **ML price prediction** using Linear Regression and Random Forest
5. **Interactive React dashboard** with 8 pages: landing, dataset explorer, IR engine, AI/ML metrics, EDA charts, analytics, workflow diagram, and documentation

---


## Features

| Page | Description |
|------|-------------|
| 🏠 **Overview** | Project summary, tech stack, ethical notes |
| 🗃️ **Dataset Explorer** | Search, filter, and paginate 300 sampled listings |
| 🔍 **IR Engine** | Live TF-IDF search with tokenization visualizer and inverted index inspector |
| 🤖 **AI / ML** | Feature importance, model metrics, prediction comparisons |
| 📊 **EDA** | Price distributions, city breakdowns, property type splits |
| 📈 **Analytics Dashboard** | Radar charts, scatter plots, area charts |
| 🔄 **Workflow** | End-to-end pipeline from scraping to deployment |
| 📄 **Documentation** | Setup instructions, API architecture notes |

---

## Tech Stack

**Frontend**
- React 18 (hooks: `useState`, `useEffect`, `useMemo`, `useCallback`, `useRef`)
- Recharts (Bar, Line, Area, Pie, Scatter, Radar charts)
- IBM Plex Mono · Bebas Neue (typography)

**Backend / Data Science**
- Python 3.11
- Jupyter Notebook
- Pandas + NumPy
- scikit-learn (LinearRegression, RandomForestRegressor)
- NLTK (tokenization)
- BeautifulSoup4 + Requests (scraping)

**IR / NLP**
- Custom TF-IDF engine (built from scratch in JS)
- Inverted index with cosine similarity ranking
- IDF-weighted keyword frequency analysis

---

## Project Structure

```
rental-market-ai/
├── RentalMarketAI.jsx             # Full React dashboard (single-file)
├── AirBnbMarketAnalyzerproj.ipynb # Data collection, EDA, and ML notebook
├── README.md
└── data/
    └── listings_sample.json       # 300-listing sample (embedded in JSX)
```

---

## Getting Started

### Prerequisites

- Node.js 18+ (for running the React app)
- Python 3.9+ (for the notebook)

### Run the React Dashboard

```bash
# If using Vite
npm create vite@latest rental-market-ai -- --template react
cd rental-market-ai
# Replace src/App.jsx with RentalMarketAI.jsx
npm install recharts
npm run dev
```

### Run the Jupyter Notebook

```bash
pip install requests beautifulsoup4 pandas numpy scikit-learn nltk
jupyter notebook AirBnbMarketAnalyzerproj.ipynb
# Run all cells in order
```

---

## Dataset

- **Total listings scraped:** 1,045
- **Sample used in dashboard:** 300
- **Cities covered:** New York, Toronto, Vancouver, London, Amsterdam, Paris, Berlin, Dublin, Tokyo
- **Fields:** listing ID, city, title, monthly price, property type, tokenized keywords
- **Source:** Craigslist rental subdomains (public listings, scraped ethically)

| City | Listings | Avg Price | Median |
|------|----------|-----------|--------|
| New York | 342 | $3,614 | $3,300 |
| Toronto | 333 | $2,880 | $2,600 |
| Vancouver | 351 | $2,542 | $2,350 |
| Amsterdam | 5 | $2,124 | $2,500 |
| London | 5 | $1,330 | $1,300 |
| Berlin | 3 | $700 | $650 |

---

## Machine Learning

Two regression models were trained to predict monthly rental price from city and property type features:

| Model | MAE | MSE | R² |
|-------|-----|-----|----|
| Linear Regression | $577.49 | 541,138 | 0.154 |
| Random Forest | $580.14 | 538,522 | 0.158 |

**Top features by importance:**
- `city_newyork` — 49.8% importance (highest positive price signal)
- `type_Studio` — 18.4% (negative price effect)
- `type_Apartment` — 13.3% (positive)
- `city_berlin` / `city_paris` — strong negative coefficients

> **Note:** Low R² (~0.16) is expected given the sparse feature set (city + type only). Adding bedroom count, square footage, and amenity flags would significantly improve performance.

---

## IR Engine

The custom TF-IDF engine is implemented entirely in JavaScript:

- **Tokenization:** lowercase split on non-word characters
- **TF:** term count normalized by document length
- **IDF:** `log((N+1) / (df(t)+1)) + 1` (smoothed)
- **Ranking:** cosine similarity between query vector and document vectors
- **Inverted index:** per-term postings lists with TF scores

Example query: `"spacious 2 bedroom with parking near subway"` returns ranked listings with per-token IDF scores shown inline.

---

## Ethical Considerations

- Data collected from **public Craigslist listings only**
- `robots.txt` compliance verified for each subdomain before scraping
- No personally identifiable information (PII) collected or stored
- Project used for **academic and educational purposes only**
- Listings are anonymized by ID; no contact details retained

---

## Limitations & Future Work

**Current limitations:**
- Small sample sizes for European cities (1–5 listings each)
- Prices in mixed currencies (not normalized to a single currency)
- Model R² ~0.16 due to limited features
- Data is a static snapshot, not real-time

**Planned improvements:**
- Real-time API scraping pipeline
- Deep NLP with BERT/sentence embeddings for richer listing semantics
- Neural collaborative filtering for recommendation
- Multi-currency normalization using live FX rates
- Bedroom count and amenity extraction from listing titles

---

## License

This project is for educational use. Scraping was performed in accordance with Craigslist's public access policies and robots.txt directives.
