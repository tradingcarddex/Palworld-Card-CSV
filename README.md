# Palworld Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Palworld Official Card Game set (**8 sets**, **525 cards**).

**Browse the full [Palworld Card Database](https://palworld.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Palworld Official Card Game set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://palworld.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Palworld-Card-CSV/main/sets/Palworld-Trial-Deck-Dawn-of-Palpagos-Red-Blue.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Palworld-Card-CSV/main/sets/Palworld-Trial-Deck-Dawn-of-Palpagos-Red-Blue.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Palworld-Card-CSV/main/sets/Palworld-Trial-Deck-Dawn-of-Palpagos-Red-Blue.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Palworld-Card-CSV/main/sets/Palworld-Trial-Deck-Dawn-of-Palpagos-Red-Blue.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Palworld Card Database](https://palworld.tradingcarddex.com/database) covers every Palworld Official Card Game set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Palworld Card Database](https://palworld.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Palworld Card CSV Index

**Total: 8 sets (525 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [Booster Pack "Dawn of Palpagos"](https://palworld.tradingcarddex.com/sets/booster-pack-dawn-of-palpagos-card-list) | 162 | [`sets/Palworld-Booster-Pack-Dawn-of-Palpagos.csv`](sets/Palworld-Booster-Pack-Dawn-of-Palpagos.csv) |
| [Booster Pack "Legends Awaken"](https://palworld.tradingcarddex.com/sets/booster-pack-legends-awaken-card-list) | 165 | [`sets/Palworld-Booster-Pack-Legends-Awaken.csv`](sets/Palworld-Booster-Pack-Legends-Awaken.csv) |
| [PR Cards (2026)](https://palworld.tradingcarddex.com/sets/pr-cards-2026-card-list) | 16 | [`sets/Palworld-PR-Cards-2026.csv`](sets/Palworld-PR-Cards-2026.csv) |
| [Sleeve & Card Set Vol.1](https://palworld.tradingcarddex.com/sets/sleeve-card-set-vol-1-card-list) | 8 | [`sets/Palworld-Sleeve-and-Card-Set-Vol-1.csv`](sets/Palworld-Sleeve-and-Card-Set-Vol-1.csv) |
| [Trial Deck "Dawn of Palpagos Green-Purple"](https://palworld.tradingcarddex.com/sets/trial-deck-dawn-of-palpagos-green-purple-card-list) | 39 | [`sets/Palworld-Trial-Deck-Dawn-of-Palpagos-Green-Purple.csv`](sets/Palworld-Trial-Deck-Dawn-of-Palpagos-Green-Purple.csv) |
| [Trial Deck "Dawn of Palpagos Red-Blue"](https://palworld.tradingcarddex.com/sets/trial-deck-dawn-of-palpagos-red-blue-card-list) | 39 | [`sets/Palworld-Trial-Deck-Dawn-of-Palpagos-Red-Blue.csv`](sets/Palworld-Trial-Deck-Dawn-of-Palpagos-Red-Blue.csv) |
| [Trial Deck "Eternal Ascent Blue-Purple"](https://palworld.tradingcarddex.com/sets/trial-deck-eternal-ascent-blue-purple-card-list) | 48 | [`sets/Palworld-Trial-Deck-Eternal-Ascent-Blue-Purple.csv`](sets/Palworld-Trial-Deck-Eternal-Ascent-Blue-Purple.csv) |
| [Trial Deck "Eternal Ascent Red-Green"](https://palworld.tradingcarddex.com/sets/trial-deck-eternal-ascent-red-green-card-list) | 48 | [`sets/Palworld-Trial-Deck-Eternal-Ascent-Red-Green.csv`](sets/Palworld-Trial-Deck-Eternal-Ascent-Red-Green.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
