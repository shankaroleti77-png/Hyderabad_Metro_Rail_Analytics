# 🚇 Hyderabad Metro Rail Analytics (Excel)

An Excel analytics project on the **Hyderabad Metro Rail network**: its three operational lines, 57 unique stations, planned extensions, and how nearby malls connect to the metro. It includes an **8-chart dashboard** built from formulas.

---

## 🎯 Objective
Understand how the Hyderabad Metro network is structured: line lengths, station spacing and density, how much it could grow with planned extensions, and which shopping malls sit next to metro stations.

## 📂 Files
| File | Description |
|---|---|
| `Hyderabad_Metro_Rail_Analytics.xlsx` | Complete workbook (data, analysis and dashboard) |
| `README.md` | Project documentation |
| `screenshots/` | Dashboard images (add yours here) |

## 📑 Workbook Structure
| Sheet | What it contains |
|---|---|
| **Overview** | 6 KPI cards, live insights and 8 charts |
| **Stations** | 59 station rows across Red, Blue and Green lines: stop number, interchange flag, nearby places |
| **Lines** | Route, length, stations, opening dates, average station spacing, station density |
| **Planned Extensions** | Four proposed stretches, with current vs planned km and stations by line |
| **Mall Connectivity** | 10 malls matched to their nearest metro station and line |

## 📊 Charts on the Dashboard
1. Route length by line (column, in line colours)
2. Stations by line (doughnut)
3. Average distance between stations (bar)
4. Station density per 10 km (column)
5. Current vs planned route length (stacked column)
6. Current vs planned stations (clustered column)
7. Malls near metro by line (column)
8. Planned growth in route length by line (bar)

## 🔍 Key Insights
- The network has **3 corridors, 57 unique stations and about 67 km** of operational route.
- The **Red Line (Miyapur–LB Nagar)** is the longest at about 29.2 km, with 27 stations roughly 1.1 km apart.
- **Ameerpet** and **MG Bus Station** are interchange stations; Parade Ground (Blue) and JBS Parade Ground (Green) are separate, linked stations.
- Planned extensions could add about **39.6 km and 34 stations**, roughly 59% growth.
- Of the 10 malls linked in this study, **8 are on the Red Line** and 2 are at HITEC City on the Blue Line.

## 🛠️ Tools & Skills
- Microsoft Excel: `COUNTIF`, `SUMIFS`, `INDEX/MATCH`, `SUMPRODUCT`, `MAX/MIN`, text formulas
- Charts with custom colours: column, bar, doughnut, stacked and clustered
- Data collection, cleaning and dashboard design

## ▶️ How to Use
1. Open `Hyderabad_Metro_Rail_Analytics.xlsx` in Excel.
2. Start on the **Overview** sheet.
3. Edit the blue values on **Lines** or **Planned Extensions**; the KPIs, insights and charts update automatically.
4. Use the filters on **Stations** to view one line or only interchange stations.

## ⚠️ Data Notes & Limitations
- Compiled from public sources: Wikipedia, L&T Metro Rail, Housing.com and NoBroker.
- Sources differ slightly (for example, Green Line has 9 or 10 stations and Blue Line is 27 or 28 km). The workbook uses the most common figures.
- **Planned extensions** come from a public Phase 2 list; timelines and routes may have changed, so verify on official HMRL / L&T pages.
- The only ridership figure found (about 475,000 per day, around 2020) may be outdated, so it is not charted.
- Some malls (such as Lulu Mall) are not linked because no confirmed nearest station was found in the sources.

## 🚀 Future Improvements
- Add station-level ridership and fare data
- Add a distance-from-station analysis for malls, offices and colleges
- Build a Power BI version with a map and slicers

## 👤 Author
**Shankar Oleti**
GitHub: [shankaroleti77-png](https://github.com/shankaroleti77-png)
