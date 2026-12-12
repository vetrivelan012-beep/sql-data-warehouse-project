# SQL Data Warehouse Project

An end-to-end data warehouse built in SQL Server. Raw ERP and CRM CSV files are loaded, cleaned and modeled through a **bronze, silver and gold** architecture into a star schema for analytics and reporting.

![Data mart (star schema)](docs/data_mart.png)

## 📖 Project Overview

In this project:

1. **Design the architecture:** a modern data warehouse with three layers, bronze, silver and gold.
2. **Build the ETL pipelines:** load the source files and move the data through the layers.
3. **Model the data:** facts and dimensions, ready for reports.
4. **Analyze it:** answer business questions with SQL.

## Architecture

The warehouse has three layers. Each layer is built from the one before it.

| Layer | Purpose | Scripts |
|---|---|---|
| **Bronze** | Raw data loaded as-is from the source CSV files | [`scripts/bronze/`](scripts/bronze) |
| **Silver** | Cleaned, standardized and integrated data | [`scripts/silver/`](scripts/silver) |
| **Gold** | Business-ready star schema (dimensions and facts) for reporting | [`scripts/gold/`](scripts/gold) |

**Bronze load process:** a stored procedure truncates each bronze table and bulk-inserts the CSV files (full load). It logs the load time per table and for the whole batch, and uses `TRY...CATCH` for error handling.

### Silver Layer Transformations

The silver load procedure (`silver.load_silver`) truncates each table and reloads it from bronze with these cleaning steps:

- **Duplicates:** keeps only the latest record per customer (using `ROW_NUMBER`) and drops rows with no customer ID
- **Text cleanup:** trims extra spaces in names and product fields
- **Standardized values:** maps codes to readable values for gender, marital status, product line and country (for example, `DE` becomes Germany and `US` becomes United States)
- **Derived columns:** splits the product key into a category ID and a product key, and calculates each product's end date from the next start date (`LEAD`)
- **Dates:** converts integer dates (YYYYMMDD) into real dates and sets invalid ones to NULL
- **Business rules:** recalculates sales (quantity x price) and price when the original value is missing or wrong, and replaces missing product costs with 0
- **ERP customer IDs:** removes the `NAS` prefix and dashes so the ERP and CRM customer IDs match, and sets future birth dates to NULL
- **Error handling and logging:** `TRY...CATCH` with load times for each table and for the whole batch

Diagrams: [Data layers](docs/data_layers.pdf) · [Data integration](docs/data_integration.png)

## Data Sources

| System | File | Contents |
|---|---|---|
| CRM | `cust_info.csv` | Customer information |
| CRM | `prd_info.csv` | Product information |
| CRM | `sales_details.csv` | Sales transactions |
| ERP | `CUST_AZ12.csv` | Additional customer details |
| ERP | `LOC_A101.csv` | Customer locations |
| ERP | `PX_CAT_G1V2.csv` | Product categories |

The files are in [`datasets/`](datasets), split into `source_crm` and `source_erp`.

## Data Model (Gold Layer)

The gold layer is a star schema with one fact table and two dimension tables:

| Table | Type | Description |
|---|---|---|
| `gold.dim_customers` | Dimension | Customer details with demographic and geographic data |
| `gold.dim_products` | Dimension | Product details and attributes |
| `gold.fact_sales` | Fact | Sales transactions (sales amount = quantity x price) |

Relationships are one-to-many, from each dimension to the fact table, using surrogate keys (`customer_key`, `product_key`).

### How the gold layer is built

The gold layer is a set of SQL views over the silver tables (`scripts/gold/ddl_gold.sql`):

- **`gold.dim_customers`:** joins the CRM customer table with the ERP customer and location tables to add birth date and country. Gender comes from the CRM, and when it's missing, from the ERP
- **`gold.dim_products`:** joins CRM products with the ERP category table and keeps only the current version of each product, filtering out historical records
- **`gold.fact_sales`:** joins sales transactions to both dimensions so each row carries the surrogate keys `customer_key` and `product_key`
- **Surrogate keys:** generated with `ROW_NUMBER()` in the dimension views

Full column list and descriptions: [Data Catalog](docs/data_catalog.md)

## Data Quality

Quality checks are SQL scripts in [`tests/`](tests):

- [`quality_check_silver.sql`](tests/quality_check_silver.sql): checks on the cleaned silver layer
- [`quality_checks_gold.sql`](tests/quality_checks_gold.sql): checks on the gold layer

## Naming Conventions

All objects use **snake_case** in English. Full rules: [Naming Conventions](docs/naming_conventions.md).

| Object | Rule | Example |
|---|---|---|
| Bronze and silver tables | `<sourcesystem>_<entity>`, keeping the source table name | `crm_cust_info` |
| Gold tables | `<category>_<entity>` (`dim_`, `fact_`) | `dim_customers`, `fact_sales` |
| Surrogate keys | `<table_name>_key` | `customer_key` |
| Technical columns | `dwh_<column_name>` | `dwh_create_date` |
| Load procedures | `load_<layer>` | `load_bronze`, `load_silver` |

## Repository Structure

```
sql-data-warehouse-project/
├── datasets/
│   ├── source_crm/              # cust_info, prd_info, sales_details
│   └── source_erp/              # CUST_AZ12, LOC_A101, PX_CAT_G1V2
├── docs/
│   ├── data_catalog.md          # gold layer data dictionary
│   ├── data_integration.png     # how the sources connect
│   ├── data_layers.pdf          # bronze, silver and gold layers
│   ├── data_mart.png            # star schema diagram
│   └── naming_conventions.md    # naming rules
├── scripts/
│   ├── init_database.sql        # creates the database and schemas
│   ├── bronze/                  # ddl_bronze.sql, proc_load_bronze.sql
│   ├── silver/                  # ddl_silver.sql, proc_load_silver.sql
│   └── gold/                    # ddl_gold.sql
├── tests/
│   ├── quality_check_silver.sql
│   └── quality_checks_gold.sql
├── LICENSE
└── README.md
```

## How to Run

1. Install SQL Server and SQL Server Management Studio (SSMS)
2. Run `scripts/init_database.sql` to create the database and the bronze, silver and gold schemas
3. Run `scripts/bronze/ddl_bronze.sql`, then `scripts/bronze/proc_load_bronze.sql`, then load the raw data with `EXEC bronze.load_bronze;`
4. Run `scripts/silver/ddl_silver.sql`, then `scripts/silver/proc_load_silver.sql`, then load the cleaned data with `EXEC silver.load_silver;`
5. Run `scripts/gold/ddl_gold.sql` to create the gold layer
6. Run the scripts in `tests/` to check data quality

> Update the CSV file paths in the bronze load procedure to match your computer.

## Skills Demonstrated

- ETL pipeline design with stored procedures in T-SQL
- Layered warehouse architecture (bronze, silver, gold)
- Cleaning, standardizing and integrating two source systems
- Dimensional modeling: star schema, surrogate keys, grain
- Data quality testing
- Documentation: data catalog, naming conventions, architecture diagrams

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Arul Vetrivelan**
Aspiring Data Engineer, Singapore
GitHub: [vetrivelan012-beep](https://github.com/vetrivelan012-beep)
