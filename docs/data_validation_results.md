# AtmoSync – Data Validation Results

## Project Contribution
Snowflake, SQL, Kafka Data Verification and dbt Integration.

## Validation Summary

| Validation | Result |
|---|---:|
| Final table records | 130 |
| Unique event IDs | 130 |
| Duplicate event IDs | 0 |
| Kafka raw records | 130 |
| dbt staging records | 130 |
| dbt intermediate records | 130 |
| dbt mart records | 4 |
| Containers processed | 4 |

## Data Completeness

The following fields were checked for NULL values:

- EVENT_ID
- CONTAINER_ID
- EVENT_TIMESTAMP
- TEMPERATURE_C
- HUMIDITY_PCT
- VIBRATION_VALUE

Result: Zero missing values in all six fields.

## Container Summary

| Container | Total Readings |
|---|---:|
| container-001 | 35 |
| container-002 | 36 |
| container-003 | 37 |
| container-004 | 22 |

## Conclusion

The Kafka raw data and dbt transformation tables were successfully verified in Snowflake. The final mart contains summary records for all four containers.

These results document the current validation status of the AtmoSync project.
