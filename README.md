# Urban Population Bar Chart Race (1976–2018)

**Which country has the most urban population?**

A data visualization and analysis project that animates global urban population rankings from 1976 to 2018, built for short-video platforms (TikTok/Instagram/LinkedIn vertical format).

---

## Demo

![Urban Population Bar Chart Race](urban_pop_demo.gif)

---

## Key Findings

Analysis of the data revealed several surprising ranking shifts:

| Year | Event |
|------|-------|
| 1982 | 🇮🇳 **India surpassed the United States** in urban population |
| 1985 | 🇧🇷 Brazil surpassed Japan |
| 1990 | 🇧🇷 Brazil surpassed Russia |
| 2003 | 🇯🇵 Japan surpassed Russia |
| 2006 | 🇮🇩 Indonesia surpassed Russia |
| 2009 | 🇮🇩 Indonesia surpassed Japan |

> Throughout the entire period (1976–2018), **China maintained the #1 position** with the highest urban population growth rate among all tracked countries.

---

## Analysis Output

The ranking overtake events above were detected automatically using a Python analysis script (`urban_pop.ipynb`), which also calculated annual growth rates and identified the fastest-growing country per year.

![Events Table](events_table.png)

---

## What's in This Repository

```
bar-chart-race-urban/
├── data_analysis/
│   └── urban_pop.ipynb      # Data analysis notebook (ranking detection, growth rates)
├── data/
│   └── ...                  # Urban population dataset
├── urban_pop_demo.gif        # Animated demo
├── events_table.png          # Analysis output: ranking overtake events
└── README.md
```

> **Note:** The visualization engine and vertical-format styling scripts are kept in a private repository. This repo showcases the data analysis component of the project.

---

## Data Analysis Highlights

The notebook (`urban_pop.ipynb`) performs the following:

- **Ranking overtake detection** — identifies every year where one country surpassed another in urban population
- **Annual growth rate calculation** — computes year-over-year growth rate (%) for each country
- **Fastest-growing country identification** — tracks which country had the highest absolute urban population growth each year
- **Margin analysis** — calculates the population difference (`diff`) at the moment of each overtake event

---

## Visualization Features

The animated bar chart race was customized from an open-source framework (MIT License) with the following modifications:

- **Vertical (9:16) format** — optimized for mobile short-video platforms
- **Social-media visual style** — redesigned from academic defaults for general audiences
- **Country flags** — added alongside each bar for instant recognition
- **Numeric rankings** — `#1`, `#2`... displayed for clarity
- **AI voiceover** — data findings narrated as a story for non-technical viewers

---

## Tools Used

| Category | Tools |
|----------|-------|
| Data Analysis | Python, Pandas, NumPy |
| Visualization | Matplotlib (custom bar chart race) |
| Environment | Jupyter Notebook |

---

## Data Source

World Bank — Urban Population dataset (via MIT open-source bar chart race package)

---

## License

The data analysis code in this repository is released under the MIT License.
The visualization and formatting scripts are maintained separately and are not included here.
