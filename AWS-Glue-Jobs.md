# What is AWS glue?

AWS Glue is a fully managed ETL (extract, transform, and load) service that makes it simple and cost-effective to categorize your data, clean it, enrich it, and move it reliably between various data stores and data streams. AWS Glue consists of a central metadata repository known as the AWS Glue Data Catalog, an ETL engine that automatically generates Python or Scala code, and a flexible scheduler that handles dependency resolution, job monitoring, and retries. AWS Glue is serverless, so there’s no infrastructure to set up or manage.

You can use the AWS Glue console to discover data, transform it, and make it available for search and querying. The console calls the underlying services to orchestrate the work required to transform your data. You can also use the AWS Glue API operations to interface with AWS Glue services. Edit, debug, and test your Python or Scala Apache Spark ETL code using a familiar development environment. 

-- <cite>[AWS Documentation](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html)<cite>


AWS Glue url: https://eu-west-2.console.aws.amazon.com/glue/


# DataEngineering Jobs

Job | Description | Inputs | Outputs
--- | --- | --- | ---
bulk_cqc_locations_download_job | Retrieves all locations from [CQC Locations API](https://anypoint.mulesoft.com/exchange/portals/care-quality-commission-5/4d36bd23-127d-4acf-8903-ba292ea615d4/cqc-syndication-1/minor/1.0/console/endpoint/%23218/). | None | Parquet formatted datafile stored in the [sfc-data-engineering bucket](https://s3.console.aws.amazon.com/s3/buckets/sfc-data-engineering?region=eu-west-2&prefix=domain%3DCQC/&showversions=false).
bulk_cqc_providers_download_job | Retrieves all providers from [CQC Providers API](https://anypoint.mulesoft.com/exchange/portals/care-quality-commission-5/4d36bd23-127d-4acf-8903-ba292ea615d4/cqc-syndication-1/minor/1.0/console/endpoint/%231085/). | None | Parquet formatted datafile stored in the [sfc-data-engineering bucket](https://s3.console.aws.amazon.com/s3/buckets/sfc-data-engineering?region=eu-west-2&prefix=domain%3DCQC/&showversions=false).
csv_to_parquet_job | Converts a source CSV formatted file or directory of files and writes them out as parquet to the provided destination | --destination: Output directory for parquet. <br> --source: Source directory for reading csv. <br> --delimiter: Delimiter used in source csv.  | Parquet formatted dataset written to destination directory.
prepare_locations_job | Cleans and prepares CQC & ASCWDS Locations for later jobs | --destination: Output directory. <br> --workplace_source: ASCWDS workplace source directory. <br> --cqc_provider_source: CQC Provider source directory <br> --cqc_location_source: CQC Location source directory  | Cleaned and prepared parquet dataset containing a subset of columns from CQC and ASCWDS.
ingest_ascwds_dataset_job | Ingests and formats ASCWDS dataset from CSV to Parquet & formats datefields properly. | --destination: Output directory for parquet. <br> --source: Source directory for reading ASCWDS dataset. <br> --delimiter: Delimiter used in source ASCWDS csv.  | Parquet formatted ASCWDS dataset


