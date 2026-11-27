# AtmoSync – Micro-Climate Arbitrage Analytics

## 1. Project Overview

AtmoSync is a data analytics project designed to process and analyze sensor readings from containers. It uses temperature, humidity and vibration measurements to identify unusual conditions and classify container risk levels.

The project uses Snowflake for data storage and SQL analysis, and dbt for data transformation and data-quality testing.

## 2. Technology Stack

- **Snowflake:** Cloud data warehouse
- **SQL:** Data loading, analysis and validation
- **dbt Core:** Data transformation and testing
- **Python:** Supporting data and project environment
- **Kafka:** Planned streaming integration with the team

## 3. Data Source

The project uses sensor CSV files:

- `Atmosync_Sensor_Data.csv`
- `Atmosync_New_Sensor_Readings.csv`

The final validated dataset contains 130 records with 130 unique event IDs.

### Sensor attributes

- EVENT_ID
- CONTAINER_ID
- EVENT_TIMESTAMP
- TEMPERATURE_C
- HUMIDITY_PCT
- VIBRATION_VALUE
- SOURCE_TYPE

## 4. Snowflake Configuration

- Database: `ATMOSYNC_DB`
- Raw schema: `RAW`
- Warehouse: `COMPUTE_WH`
- Role: `ACCOUNTADMIN`
- Final analysis table: `SENSOR_DATA.PUBLIC.ATMOSYNC_READINGS_FINAL`

## 5. SQL Work

SQL scripts were created for:

- Database and table setup
- CSV file format and stage creation
- Data loading
- Sensor data analysis
- Temperature and humidity analysis
- Vibration alerts
- Container risk classification
- Duplicate and null-value validation
- Sensor performance summaries

## 6. dbt Model Structure

The dbt project contains three main models:

### Staging Model
`stg_atmosync_readings.sql`

Reads the validated sensor data from Snowflake.

### Intermediate Model
`int_atmosync_sensor_metrics.sql`

Creates temperature, humidity and vibration status classifications.

### Mart Model
`mart_atmosync_container_summary.sql`

Generates container-level summaries, averages, maximum values and risk classifications.

## 7. Data Quality Testing

Seven dbt data-quality tests were executed successfully.

- Event ID not-null validation
- Event ID uniqueness validation
- Container ID not-null validation
- Event timestamp not-null validation
- Mart container ID not-null validation
- Mart container ID uniqueness validation
- Total readings not-null validation

**Latest test result:** PASS = 7, ERROR = 0.

## 8. Final Analytics Validation

The final mart was queried successfully in Snowflake.

Observed results:
- 4 containers
- Container-level reading counts: 35, 36, 37 and 22
- All four containers classified as HIGH RISK under the implemented rules.

## 9. How to Run the dbt Project

Open PowerShell and navigate to the dbt project directory:

```powershell
cd "C:\Users\gmham\AtmoSync_dbt\AtmoSync"
```

Check dbt configuration:

```powershell
dbt debug
```

Build the models:

```powershell
dbt run
```

Execute data-quality tests:

```powershell
dbt test
```

## 10. Project Outcome

The project successfully loads and analyzes sensor data in Snowflake, transforms readings using dbt models, produces container-level analytics and validates data quality through seven passing tests.

---

**Project:** AtmoSync – Micro-Climate Arbitrage Analytics  
**Role:** Data Associate L1 Intern  
**Primary Responsibilities:** Snowflake, SQL and dbt transformations