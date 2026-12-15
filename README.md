# Computer Infrastructure - Assessment

This repository contains my assessment work for the 'Computer Infrastructure' module delivered by [ATU](https://atu.ie).

## Assessment Overview

This assessment involves applying computer infrastructure concepts through practical programming tasks using Python. The work explores the use of Python scripts, data handling, automation and development tools to complete a series of problems.

## Contents

- `.github/workflows/stocks.yml` - GitHub Actions workflow for automating the execution of `stocks.py`.
- `data/` - Folder containing datasets generated and used throughout the assessment.
- `plots/` - Folder containing plots and visualisations generated throughout the assessment.
- `problems.ipynb` - Jupyter notebook containing the assessment problems and solutions.
- `AGENTS.md` - Instructions and guidelines for using AI as a learning and programming aid.
- `.gitignore` - Files and folders that should not be included in the Git repository.
- `requirements.txt` - Python packages required for the project.
- `stocks.py` - Python script for downloading stock market data and generating plots.

## Assessment Problems

The assessment covers the following problems:

- **Problem 1:** Using the yfinance library to retrieve historical stock market data for selected companies and save the data as CSV files.

- **Problem 2:** Reading stock market data, calculating percentage changes in closing prices and creating plots to compare the performance of different companies.

- **Problem 3:** Creating an executable Python script (stocks.py) to download stock market data and generate visualisations.

- **Problem 4:** Using GitHub Actions to automate the execution of Python scripts and scheduled data collection.

## Requirements

The project uses Python and the following main libraries and modules:

- Jupyter Notebook
- NumPy
- yfinance
- Matplotlib
- datetime
- Pandas
- os

All required packages are listed in `requirements.txt`.

## Data Source

Stock market data is retrieved from [Yahoo Finance](https://finance.yahoo.com) using the Python `yfinance` library.

## How to Clone and Run This Repository

Clone the repository and install the required packages:

```bash
git clone https://github.com/johncrumlish25/computer-infrastructure.git
pip install -r requirements.txt
jupyter notebook problems.ipynb