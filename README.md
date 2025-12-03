# Stock Market ETL Pipeline

Automated pipeline to fetch, transform, and analyze stock market data using Python, Databricks, and AWS S3.

## Features
- Real-time stock data extraction from financial APIs
- Data cleaning, validation, and feature engineering with pandas
- Load to Databricks Delta Lake tables
- AWS S3 integration for data storage
- Analytical dashboards and insights generation

## Tech Stack
- **Python 3.9+** | pandas | requests
- **Cloud**: Databricks | AWS S3/EC2
- **Notebook**: Google Colab / Jupyter
- **ETL**: API → Transform → Delta Lake → Analytics

## Quick Start
1. Clone repo: `git clone https://github.com/kavya6170/stock-etl-pipeline`
2. Open `stock_etl_pipeline.ipynb` in Colab/VS Code
3. Add your API keys in Colab secrets (Alpha Vantage/Yahoo Finance)
4. Run cells sequentially: Extract → Transform → Load
5. View results in Databricks workspace

## Prerequisites
pip install -r requirements.txt

text
- Databricks workspace access
- AWS credentials (IAM role)
- Financial API key

## Project Structure
stock-etl-pipeline/
├── README.md # This file
├── stock_etl_pipeline.ipynb # Main Colab notebook
├── requirements.txt # Python dependencies
├── config.yaml # API/Cloud configs (add later)
└── .gitignore # Python/Databricks ignores

text

## Results
- Daily stock metrics dashboard
- Technical indicators (RSI, MACD, Moving Averages)
- Portfolio performance analytics

## Author
**Kavya Chougule**  
PG-DBDA Student @ CDAC Kharghar  
[LinkedIn](https://linkedin.com/in/kavya6170) | [GitHub](https://github.com/kavya6170)

## License
MIT License - feel free to use and contribute!
Additional Files to Add
Create these files in VS Code and commit:

requirements.txt

text
pandas==2.1.4
requests==2.31.0
pyspark==3.5.0
delta-spark==3.1.0
boto3==1.34.0
python-dotenv==1.0.0
.gitignore

text
# Colab
*.ipynb_checkpoints
colab.env
output/
__pycache__/

# Databricks
.dbc
.delta.log

# AWS
.aws/
credentials*

# Env
.env
config.yaml
