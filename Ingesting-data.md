## CQC data


## ASC WDS data


## ONS data

We use ONS data to join against postcodes of workplaces in order to get the current geographical region where a workplace is situated.

The current process is to manually upload the [ONS postcode directory CSV](https://geoportal.statistics.gov.uk/search?collection=Dataset&sort=-created&tags=all(PRD_ONSPD)) to the [ONS domain of raw data S3 bucket](s3://sfc-data-engineering-raw/domain=ONS/). Alongside the main postcode directory, any supporting lookup CSV's for fields that we will utilise should be uploaded in the dataset`[postcode-directory-field-lookups](https://s3.console.aws.amazon.com/s3/buckets/sfc-data-engineering-raw?region=eu-west-2&prefix=domain%3DONS/dataset%3Dpostcode-directory-field-lookups/&showversions=false)` and be partitioned by the same date as the main data file.

Once the CSV's have been added, run the glue job [ingest_ons_data_job](https://eu-west-2.console.aws.amazon.com/gluestudio/home?region=eu-west-2#/editor/job/main-ingest_ons_data_job/runs), to copy the data to the [main datasets bucket](s3://sfc-main-datasets/domain=ONS/) and convert it to parquet file format.
Then run the glue job [main-denormalise_ons_data_job](https://eu-west-2.console.aws.amazon.com/gluestudio/home?region=eu-west-2#/editor/job/main-denormalise_ons_data_job/runs), which uses the uploaded lookup tables to replace the codes values in the fields where a lookup CSV has been provided with the human-readable value.
If you wish to query the data in Athena, you then need to run the crawler [main-data_engineering_ONS](https://eu-west-2.console.aws.amazon.com/glue/home?region=eu-west-2#crawler:name=main-data_engineering_ONS). To query the lookup tables in Athena, you need to run the crawler [main-data_engineering_ONS_lookups](https://eu-west-2.console.aws.amazon.com/glue/home?region=eu-west-2#crawler:name=main-data_engineering_ONS_lookups)