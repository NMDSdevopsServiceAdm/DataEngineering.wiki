## Using PyDeequ in Glue jobs

-- [_PyDeequ documentaion_](https://pydeequ.readthedocs.io/en/latest/pydeequ.html)

-- [_AWS blog on implementing PyDeequ checks_](https://aws.amazon.com/blogs/big-data/monitor-data-quality-in-your-data-lake-using-pydeequ-and-aws-glue/)

-- [_PyDeequ Github_](https://github.com/awslabs/python-deequ)

-- [_An example glue job running some of the checks on the ASC WDS workplace dataset_](https://eu-west-2.console.aws.amazon.com/gluestudio/home?region=eu-west-2#/editor/job/main-collect_dq_metrics_on_workplaces_job_job/runs)

### Storing metrics
PyDeequ will write metrics to a JSON file in S3 for each dataset. 
It then uses this in the future to do anomaly checks on incoming data. 
You can specify tags to store alongside these metrics to help you identify the data. 

The metrics can be stored alongside the source data. 
(In the crawler configuration, we have specified for JSON files to be excluded from the crawl so it doesn’t try and include the metrics in the dataset.)

This example code creates a repository to specify the location to store them and a result key to add tags. 

```python
from pydeequ.repository import FileSystemMetricsRepository, ResultKey

metrics_location = f"{source_s3_location}metrics.json"
metricsRepository = FileSystemMetricsRepository(spark, metrics_location)
result_key = ResultKey(spark_session=spark, tags={
        "dataset": "workplace",
        "domain": "ASCWDS",
  })
```

### Adding verification checks

There are different types of verification checks **fact-checking of data values** and **historical analysis of the dataset** being processed.

- **Fact-checking of data values**: involves validating the values of columns and checking that they conform to set
standards.
For example, an ID column only contains unique values or values in a the given column should be in a specific range, between a minimum and
maximum value.
- **Historical analysis of the dataset**: this involves analysing a dataset as it evolves over time and testing that the new data is consistent with a baseline. This requires having a profile or baseline of the data to compare to.

Below are examples of these two types of data quality tests.

**Fact-checking**

The list of checks available from PyDeequ can be found [here](https://pydeequ.readthedocs.io/en/latest/pydeequ.html#module-pydeequ.checks).

This example is checking three things 

- There is a value in every row for `establishmentid`
- The combination of `establishmentid` and `import_date` created a unique key
- No row has a value of 0 or below for `totalstaff`

```python
from pydeequ.verification import VerificationSuite, VerificationResult
from pydeequ.repository import FileSystemMetricsRepository, ResultKey
from pydeequ.anomaly_detection import RelativeRateOfChangeStrategy


metrics_location = f"{source_s3_location}metrics.json"
metricsRepository = FileSystemMetricsRepository(spark, metrics_location)
result_key = ResultKey(spark_session=spark, tags={
        "dataset": "workplace",
        "domain": "ASCWDS",
  })

verificationSuite = (
	VerificationSuite(spark)
    .onData(df)
    .addCheck(
          Check(spark, CheckLevel.Error, "Data quality failure")
          .isComplete("establishmentid")
          .hasUniqueness(["establishmentid", "import_date"])
					.hasMin("totalstaff", lambda: x: x > 0, "The minimum value of totalstaff is greater than 0")
    )
)

check_results = VerificationResult.checkResultsAsDataFrame(spark, verificationSuite.run())

has_error = check_results.where(check_results.constraint_status == "Failure")

if has_error.count() > 0:
	spark.sparkContext._gateway.close()
        spark.stop()
	raise Exception("Data quality checks failed")

# Only update the metrics repository if checks succeed.
# Otherwise the next time anomaly check runs it will compare against "incorrect" metrics.
anomalyVerificationSuite.saveOrAppendResult(resultKey).run()
```

**Historical analysis**

You can only run these if you have already got some historic metrics in the repository, otherwise you will get an error message. So you will first have to run the standard verification constraint checks first (using the fact-checking section) and then add the anomaly checks.

The list of checks available from PyDeequ can be found [here](https://pydeequ.readthedocs.io/en/latest/pydeequ.html#module-pydeequ.anomaly_detection).

Here is an example of checking if the size of the dataframe has increased by more than twice the previous size.

```python
from pydeequ.verification import VerificationSuite, VerificationResult
from pydeequ.repository import FileSystemMetricsRepository, ResultKey
from pydeequ.anomaly_detection import RelativeRateOfChangeStrategy


metrics_location = f"{source_s3_location}metrics.json"
metricsRepository = FileSystemMetricsRepository(spark, metrics_location)
result_key = ResultKey(spark_session=spark, tags={
        "dataset": "workplace",
        "domain": "ASCWDS",
  })

anomalyVerificationSuite = VerificationSuite(spark) \
    .onData(df) \
    .useRepository(metricsRepository) \
    .addAnomalyCheck(RelativeRateOfChangeStrategy(maxRateIncrease = 2.0), Size())

check_results = VerificationResult.checkResultsAsDataFrame(spark, anomalyVerificationSuite.run()

has_error = check_results.where(check_results.constraint_status == "Failure")

if has_error.count() > 0:
	spark.sparkContext._gateway.close()
        spark.stop()
	raise Exception("Data quality checks failed")

# Only update the metrics repository if checks succeed.
# Otherwise the next time anomaly check runs it will compare against "incorrect" metrics.
anomalyVerificationSuite.saveOrAppendResult(resultKey).run()
```

## A bug in PyDeequ
There is a [defect with PyDeequ](https://github.com/awslabs/python-deequ/issues/7) which causes the Glue Spark session to hang if any exception is thrown during the code. While this issue still exists, you need to wrap your data quality code in a "try/finally" block like the following example.
```python
try:
  ...
finally:
    spark_session.sparkContext._gateway.close()
    spark_session.stop()
```

## Setting up PyDeequ in the pipeline

To install necessary packages in the pipelines we have:

Download the Deequ jar (a jar file is a collection of java class, zipped up) and add it to the dependencies folder
```
wget https://repo1.maven.org/maven2/com/amazon/deequ/deequ/1.0.3/deequ-1.0.3.jar -O dependencies/deequ-1.0.3.jar
```
Install the PyDeequ package using pip, then zip it up and add to the dependencies folder
```
pip3 install -t ./target pydeequ==1.0.1
cd target && zip -r pydeequ-1.0.1.zip pydeequ
```

The dependencies folder is then uploaded to S3 with the other dependencies that we compile in the pipeline.

The S3 URI for zip files will need to be passed to glue jobs in the arguments to be used in that glue job. This has been done for all jobs in the glue job module.