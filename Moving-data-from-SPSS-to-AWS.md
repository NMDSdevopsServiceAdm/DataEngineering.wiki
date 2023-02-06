# Context
Moving data from SPSS files into parquet format on AWS.

# Problems
1. When exporting date variables from .sav to .csv, the day and month are reversed, corrupting the value.
2. PySpark date type only accepts dates in the format yyyy-mm-dd

# Solution
1. Set date variables in SPSS to the format yyyy/mm/dd
2. Change date variables in SPSS to string variables.
3. Export .sav to .csv.
4. Create and test PySpark Schema for dataset.
5. Run spss_csv_to_parquet.py (and the appropriate schema) through the terminal to save parquet to own computer.
6. Upload parquet files to S3 main datasets>dataengineering bucket.
7. Run main data engineering glue crawler.
8. Data should be available in Athena.