# End-to-End Data Integration Project with Snowflake, Python, SQL & Power BI

## Overview
This project demonstrates a comprehensive end-to-end data integration solution utilizing modern data stack technologies including Snowflake, Python, SQL, and Power BI. It showcases the implementation of a robust data warehouse and business intelligence solution for real-world data processing and analysis.

## Technologies Used
- **Snowflake**: Cloud-based data warehouse platform
- **Python**: Data processing and ETL operations
- **SQL**: Data querying and transformation
- **Power BI**: Data visualization and reporting

## Project Architecture
The project follows a modern data architecture with the following components:

1. **Data Ingestion Layer**
   - Source data integration
   - Data extraction processes
   - Raw data landing

2. **Data Processing Layer**
   - ETL/ELT pipelines
   - Data transformation
   - Data quality checks

3. **Data Warehouse Layer (Snowflake)**
   - Structured data storage
   - Performance optimization
   - Data modeling

4. **Analytics Layer (Power BI)**
   - Dashboard creation
   - Interactive visualizations
   - Business insights

## Key Features
- End-to-end data pipeline implementation
- Automated ETL/ELT processes
- Scalable data warehouse architecture
- Interactive dashboards and reports
- Data quality monitoring
- Performance optimization

## Project Structure
```
project/
├── Python Files/
│   ├── DateDimension.py          # Date dimension generator
│   ├── DimCustomerData.py        # Customer dimension generator
│   ├── DimProductData.py         # Product dimension generator
│   ├── DimStoreData.py          # Store dimension generator
│   ├── Historical_Sales_Data.py  # Historical sales data generator
│   └── Burst_Store_Data.py      # Burst mode store data generator
├── One Time Load/
│   ├── DateLoyalty/DimLoyaltyInfo.csv     
│   ├── DimCustomer/DimCustomerData.csv      
│   ├── DimProduct/DimProductData.csv       
│   ├── DimStore/DimStoreData.csv         
│   └── DimDate/DimDate.csv
├── Lookup Data/
│   └── LookupFile.xlsx          # Reference data for dimensions
└── Landing Directory/           # Landing zone for generated files
```

## Setup and Installation

1. Clone the repository
```bash
git clone https://github.com/Saisohithk/End-to-End-DWBI-project-Data-Integration-with-Snowflake-Python-SQL-Power-BI.git
```

2. Set up Snowflake environment
   - Configure Snowflake account
   - Create necessary databases and schemas
   - Set up warehouse configurations

3. Configure Python environment
```bash
pip install -r requirements.txt
```

4. Set up Power BI
   - Install Power BI Desktop
   - Configure data source connections
   - Import project templates

## Usage
1. Run dimension data generators first to create reference data
2. Generate historical sales data for initial load
3. Use burst mode generator for incremental data loads
4. Load generated CSV files into Snowflake
5. Connect Power BI to Snowflake for visualization

## Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## License
This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Connect
- 📫 Email: Saisohithkommana@gmail.com
- 💻 GitHub: [Saisohithk](https://github.com/Saisohithk)
- 🔗 LinkedIn: [Sai Sohith](www.linkedin.com/in/sai-sohith-410s62s11)

## Acknowledgments
- Snowflake Documentation
- Python Community
- Power BI Community
