# Time Series Analysis of Sector-Specific ETFs

A comprehensive statistical analysis project examining the time series characteristics and volatility patterns of sector-specific Exchange-Traded Funds (ETFs).

## Project Overview

This project conducts an in-depth time series analysis of five sector-specific ETFs to understand their return patterns, volatility clustering, and statistical properties. The analysis employs various econometric techniques including GARCH modeling, stationarity testing, and autocorrelation analysis.

## ETFs Analyzed

The project focuses on the following Vanguard sector ETFs:

- **VAW** - Materials Sector ETF
- **VDE** - Energy Sector ETF  
- **VFH** - Financials Sector ETF
- **VIS** - Industrials Sector ETF
- **VPU** - Utilities Sector ETF

## Data Sources

- **Primary Data**: Daily OHLC (Open, High, Low, Close) and volume data from Yahoo Finance API
- **Time Period**: March 11, 2023 to March 11, 2025
- **Frequency**: Daily observations
- **Data Storage**: CSV files in the `asset_data/` directory

## Methodology

### 1. Data Preprocessing
- Download daily price data using the `quantmod` package
- Calculate simple returns using the formula: `(close - open) / open`
- Synchronize timestamps across all assets using 3-minute bins
- Handle missing values and ensure data consistency

### 2. Statistical Analysis
- **Stationarity Testing**: Augmented Dickey-Fuller (ADF) tests
- **Autocorrelation Analysis**: ACF and PACF plots for returns and squared returns
- **Volatility Modeling**: GARCH model fitting and analysis
- **Return Distribution**: Analysis of return characteristics

### 3. Visualization
- Time series plots of asset returns
- ACF/PACF correlation plots
- Volatility clustering analysis
- Comparative analysis across sectors

## Project Structure

```
├── README.md                          # Project documentation
├── PSTAT_99_in_R.Rmd                 # Main R Markdown analysis (original)
├── PSTAT_99_Revised.Rmd              # Revised analysis with daily data
├── PSTAT_99_in_R.nb.html             # HTML notebook output (original)
├── PSTAT_99_Revised.nb.html          # HTML notebook output (revised)
├── PSTAT_99_Research_Paper.pdf       # Research paper and findings
├── asset_data/                       # Raw data files
│   ├── VAW_1d.csv                    # Materials sector daily data
│   ├── VDE_1d.csv                    # Energy sector daily data
│   ├── VFH_1d.csv                    # Financials sector daily data
│   ├── VIS_1d.csv                    # Industrials sector daily data
│   └── VPU_1d.csv                    # Utilities sector daily data
└── figures_and_graphs/               # Generated visualizations
    ├── Asset_returns_over_3min_bins.png
    ├── acf_and_pacf_of_VAW_squared_returns.png
    ├── acf_of_vaw_returns.png
    ├── simple_asset_returns_of_marginal_assets.png
    └── white_noise_moving_average.png
```

## Required R Packages

Install the following packages before running the analysis:

```r
install.packages(c(
  "xts",           # Time series objects
  "zoo",           # Time series infrastructure
  "quantmod",      # Financial data retrieval
  "dplyr",         # Data manipulation
  "purrr",         # Functional programming
  "ggplot2",       # Data visualization
  "forecast",      # Time series forecasting
  "FinTS",         # Financial time series
  "tseries",       # Time series analysis
  "rugarch",       # GARCH modeling
  "visdat",        # Data visualization
  "ggfortify",     # ggplot2 extensions
  "tidyr"          # Data tidying
))
```

## Usage

### Running the Analysis

1. **Clone the repository** or download the project files
2. **Install required packages** using the code snippet above
3. **Open R or RStudio** and set the working directory to the project folder
4. **Run the analysis**:
   - For the original minutely analysis: Open `PSTAT_99_in_R.Rmd`
   - For the revised daily analysis: Open `PSTAT_99_Revised.Rmd`
5. **Knit the R Markdown** files to generate HTML reports

### Data Download

The revised analysis automatically downloads data using the Yahoo Finance API:

```r
library(quantmod)
tickers <- c("VAW", "VDE", "VFH", "VIS", "VPU")
start_date <- as.Date("2023-03-11")
end_date <- as.Date("2025-03-11")
```

## Key Findings

The analysis reveals several important characteristics:

- **Volatility Clustering**: Evidence of GARCH effects in sector ETF returns
- **Stationarity**: Most return series exhibit stationary properties
- **Sector Differences**: Distinct volatility patterns across different sectors
- **Autocorrelation Patterns**: Limited linear autocorrelation but significant volatility autocorrelation

## Files Description

- **`PSTAT_99_in_R.Rmd`**: Original analysis using high-frequency (minutely) data
- **`PSTAT_99_Revised.Rmd`**: Revised analysis using daily data from Yahoo Finance
- **`PSTAT_99_Research_Paper.pdf`**: Comprehensive research paper with detailed findings
- **`asset_data/*.csv`**: Daily OHLC data for each ETF
- **`figures_and_graphs/*.png`**: Generated plots and visualizations

## Technical Requirements

- **R Version**: 4.0 or higher
- **Operating System**: Cross-platform (Windows, macOS, Linux)
- **Memory**: Sufficient RAM for time series computations
- **Internet Connection**: Required for data download via Yahoo Finance API

## Contributing

This project was developed as part of PSTAT 99 coursework. For questions or contributions:

1. Review the research paper for methodology details
2. Check the R Markdown files for implementation specifics
3. Examine the generated visualizations for analysis insights

## License

This project is for educational and research purposes. Data is sourced from publicly available financial APIs.

## Acknowledgments

- Yahoo Finance for providing free financial data API
- R community for excellent time series analysis packages
- PSTAT 99 course instructors and resources

---

*Last Updated: August 2025*
