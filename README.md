# Nigeria Power Grid Analysis ⚡

An exploratory data analysis of electricity and power-grid performance across **Abuja, Lagos, and Kano** over a 10-day period.

The project uses Python-based analysis and visualization to compare revenue, outage duration, and grid reliability across the three locations.

## 📊 Highlights

- **Lagos** generated the highest revenue at **₦375 million**, while recording **10 hours of outages**.
- **Kano** experienced the longest outage duration at **14 hours**, making it the least reliable location in this analysis.
- **Abuja** recorded the shortest outage duration at **9 hours**, indicating the most stable grid performance among the locations examined.

> These findings describe the included 10-day sample and should not be interpreted as a long-term ranking of Nigeria's power infrastructure.

## 🖼️ Visualization

![Nigeria power-grid analysis visualization](nigeria_electricity_insights_scifi.png)

The chart uses a cyberpunk-inspired dark theme to make comparisons between locations easier to explore visually.

## 📁 Project Files

| File | Description |
| --- | --- |
| [`nigeria_power_analysis.ipynb`](nigeria_power_analysis.ipynb) | Jupyter Notebook containing the analysis and visualizations |
| [`nigeria_electricity_insights_scifi.png`](nigeria_electricity_insights_scifi.png) | Exported summary visualization |

## 🛠️ Built With

- [Python](https://www.python.org/)
- [Pandas](https://pandas.pydata.org/) — data manipulation and analysis
- [Matplotlib](https://matplotlib.org/) — data visualization
- [Jupyter Notebook](https://jupyter.org/) — interactive analysis environment

## 🚀 Getting Started

### Prerequisites

Install Python 3.9 or newer, then install the core dependencies:

```bash
pip install pandas matplotlib notebook
```

### Run the analysis

1. Clone the repository:

   ```bash
   git clone https://github.com/Boykvsh/nigeria-power-grid-analysis.git
   cd nigeria-power-grid-analysis
   ```

2. Start Jupyter Notebook:

   ```bash
   jupyter notebook nigeria_power_analysis.ipynb
   ```

3. Run the notebook cells from top to bottom to reproduce the analysis and charts.

## 🔍 Questions Explored

- Which location generated the most revenue?
- Which location experienced the longest outages?
- How did grid reliability compare across Abuja, Lagos, and Kano?

## 📌 Limitations

- The analysis covers only 10 days of data.
- It includes three locations and may not represent nationwide grid performance.
- Results depend on the quality, completeness, and definitions used in the underlying dataset.

## 🤝 Contributing

Suggestions, corrections, and improvements are welcome. Open an issue or submit a pull request with a clear description of your changes.

## 📄 License

No license has been specified for this repository yet. Add a license if you would like others to reuse, modify, or distribute the project legally.
