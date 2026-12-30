# 🏦 ETL-Project-Web-scrapping-financial-data
A school project that can serve as an introdoction to Data Engineering !

This project aims to introduce two essential pillars of data-related professions: 
**The ETL process** ( Extract - Transform - Load ), which is fondamental to Data Engineering
**The responsible use of AI** which as become a central tool in data manipulation and analysis.

We designed a mini automated data-processing pipeline, rom extracting data from the web ( Extraxt), through transforming it ( Transform), to exporting it into different formats ( Load:CSV,XLSX, etc.)

This project also allowed me to explore how AI can help you generate code while developping a critical perspective on its uses, limiations and ethical and environmental implications.

## 🎯 Goal

Banks publish their annual accounts in the **Bulletin des Annonces Légales Obligatoires (BALO)**. This data is available through an open API, but the NBI is buried inside a long block of text. This project automates the whole process:

1. **Extract**: query the API for each bank (using its SIREN number)
2. **Transform**: locate the NBI in the announcement text and isolate the figures for years *n* and *n-1*
3. **Load**: compile the results into a table and save them as `.xlsx`

---

## 🔄 How it works

```
List of the 12 banks (name + SIREN)
          │
          ▼
BALO API (Opendatasoft / DILA)  ── filter: SIREN + 2026 publications
          │
          ▼
"Comptes annuels" (annual accounts) announcement text (ftcontent field)
          │
          ▼
extraire_pnb() function: finds "Produit net bancaire" + reads the figures
          │
          ▼
pandas DataFrame  ──►  PNB_banques.xlsx (Downloads folder)
```

---

## 🗂️ Data

- **Source**: [BALO – DILA, Journal officiel](https://journal-officiel-datadila.opendatasoft.com) through the Opendatasoft Explore v2.1 API
- **Dataset**: `balo`
- **Fields used**:
  - `siren`: bank identifier (filter)
  - `dateparution`: publication date (filtered on 2026)
  - `facette_categorie_libelle`: announcement type (only "Comptes annuels" is kept)
  - `ftcontent`: full text of the announcement, which contains the NBI

### Banks studied

| Bank | SIREN |
|---|---|
| Banque Populaire Méditerranée | 058801481 |
| Banque Populaire Alsace Lorraine Champagne | 356801571 |
| Banque Populaire du Nord | 457506566 |
| Banque Populaire Bourgogne Franche-Comté | 542820352 |
| Banque Populaire Val de France | 549800373 |
| Banque Populaire Rives de Paris | 552002313 |
| Bred – Banque Populaire | 552091795 |
| Banque Populaire du Sud | 554200808 |
| Banque Populaire Occitane | 560801300 |
| Banque Populaire Auvergne Rhône Alpes | 605520071 |
| Banque Populaire Aquitaine Centre Atlantique | 755501590 |
| Banque Populaire Grand Ouest | 857500227 |

---

## ⚙️ Installation

**Requirements**: Python 3.9 or higher.

```bash
pip install requests pandas openpyxl
```

| Library | Purpose |
|---|---|
| `requests` | API calls |
| `pandas` | building the results table |
| `openpyxl` | writing the Excel file |
| `pathlib` | locating the Downloads folder (included with Python) |

---

## ▶️ Usage

1. Close `PNB_banques.xlsx` if it is open in Excel.
2. Run the script:

```bash
python projet_etl.py
```

(or press **F5** in Spyder)

3. The file `PNB_banques.xlsx` is created **automatically in the user's Downloads folder**, with no path to configure.

---

## 📊 Output

The Excel file contains one row per bank:

| Bank | SIREN | Publication date | NBI year n | NBI year n-1 |
|---|---|---|---|---|
| Banque Populaire Méditerranée | 058801481 | 2026-05-29 | 419549 | 391816 |
| … | … | … | … | … |

> Amounts are those of the published annual accounts, probably expressed in thousands of euros. Check this against the original announcement.

---

## 🧩 Script structure

| Step | Content |
|---|---|
| 1 | List of dictionaries for the banks (`societes_noms`, `siren`) |
| 2 | `extraire_pnb(data, champ)` function: locates the NBI and returns `n` and `n-1` |
| 3 | Loop over the 12 banks: API request, extraction, compilation |
| 4 | Export of the DataFrame to Excel in the Downloads folder |

### How `extraire_pnb` works

- only looks at announcements in the **"Comptes annuels"** category;
- finds the first occurrence of "produit net bancaire";
- reads the groups of digits that follow (e.g. `419 549 391 816`);
- splits them into two halves: year *n* (`419549`) and year *n-1* (`391816`);
- returns `None` if nothing is found.

---

## ⚠️ Limitations

- The date filter is fixed to **2026**: a bank that published its annual accounts outside this period will show empty cells.
- Splitting the two numbers assumes they have **the same number of digit groups**. If one of them has a different order of magnitude, the result may be wrong, so a manual check is recommended.
- The structure of announcement texts is not standardized: the script is adapted to the observed format.
- The API is limited to 100 results per request.

---

## 🚀 Possible improvements

- Handle several publication years (one Excel sheet per year)
- Automatically detect the unit (k€, M€)
- Add unit tests for `extraire_pnb`
- Add a visualization (NBI per bank chart)

---

## 👤 Author

Project by **Céleste KINVIDI**, University of Reims Champagne-Ardenne.
