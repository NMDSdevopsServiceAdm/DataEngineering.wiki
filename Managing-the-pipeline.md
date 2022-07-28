## Step functions
 
We are using AWS Step Functions for the orchestration of our pipeline. Step functions let you run a combination of glue jobs, crawlers and a number of other AWS services in a specific order. The combination of these tasks is referred to as a state machine within AWS. It also has a nice UI to view the definition and execution of the step functions and a visual editor to make changes.

We have two main step functions
- The first, [`main-IngestASCWDS`](https://eu-west-2.console.aws.amazon.com/states/home?region=eu-west-2#/statemachines/view/arn:aws:states:eu-west-2:344210435447:stateMachine:main-IngestASCWDS), is a step function which is triggered when a worker or workplace CSV file is added to the [raw datasets S3 bucket](https://console.aws.amazon.com/s3/buckets/sfc-data-engineering-raw?region=eu-west-2&prefix=domain%3DASCWDS/&showversions=false). When triggered it runs a job to ingest the ASCWDS worker or workplace CSV in to the platform, converting it to parquet format.
- The second, [`main-DataEngineeringPipeline`](https://eu-west-2.console.aws.amazon.com/states/home?region=eu-west-2#/statemachines/view/arn:aws:states:eu-west-2:344210435447:stateMachine:main-DataEngineeringPipeline) runs all of our transformational glue jobs.

-- [_AWS Documentation_](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) 

AWS Step functions URL: https://eu-west-2.console.aws.amazon.com/states/

### How to schedule step functions

We use eventbridge to schedule step functions. They can be scheduled from a number of events occurring, the most useful for us being when an object is added to S3 or scheduled at a specific time (e.g. every Monday at 9am).

To do this up you would need to add both an eventbridge rule and event target in Terraform.
The eventbridge rule creates an event either at a specified time or when something is added to S3 and the event target, starts the step function when the event fires.

We already have an example of these [here](https://github.com/NMDSdevopsServiceAdm/DataEngineering/blob/main/terraform/pipeline/eventbridge.tf).
The event in this example is created when an S3 object is added to the raw datasets bucket and the target is to trigger the `main-IngestASCWDS` step function.

If adding a new rule to trigger a step function, you can re-use the IAM role created in this file as long as you add the ARN for the new step function (state machine) to the policy.


- [_AWS Documentation for triggering a step function when an object is added to S3 using the console_](https://docs.aws.amazon.com/step-functions/latest/dg/tutorial-cloudwatch-events-s3.html)
- [_AWS Documentation for triggering a step function execution at a pre-scheduled time using the console_](https://docs.aws.amazon.com/step-functions/latest/dg/tutorial-cloudwatch-events-s3.html)
- [_Terraform documentation to setup an eventbridge rule_](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_rule)
- [_Terraform documentation to setup an eventbridge target_](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_target)


### How to subscribe to error notification

The [`main-DataEngineeringPipeline`](https://eu-west-2.console.aws.amazon.com/states/home?region=eu-west-2#/statemachines/view/arn:aws:states:eu-west-2:344210435447:stateMachine:main-DataEngineeringPipeline) step function will send out a notification if any of the steps fail.

To subscribe an email address to receive these notifications head over to [the `main-pipeline-failures` topic](https://eu-west-2.console.aws.amazon.com/sns/v3/home?region=eu-west-2#/topic/arn:aws:sns:eu-west-2:344210435447:main-pipeline-failures) in AWS simple notification service, then click "Create Subscription".
Select Email as the protocol then enter the email address you wish to receive these notifications under Endpoint.
You will then receive an email from AWS asking you to confirm the subscription, you won't receive any notifications until you do this.


## Handling schema changes

### If a schema outside of the SfC data engineering domain changes

__If extra columns are added__ and we want to use them in downstream jobs then we need to store the data as a new version in S3, for example, we have two versions in S3 for the [worker dataset](https://s3.console.aws.amazon.com/s3/buckets/sfc-main-datasets?region=eu-west-2&prefix=domain%3DASCWDS/dataset%3Dworker/&showversions=false).

In the downstream jobs, we can read the data into separate data frames and add dummy columns to the versions of data before the field was added. An example of this can be seen in the [prepare workers glue job](https://github.com/NMDSdevopsServiceAdm/DataEngineering/blob/26db02cdd2a453196db7e4ede88d60059563dc52/jobs/prepare_workers.py#L104).
Here we use the schema of the newer version of data to identify missing columns, add them to the old version with all null values then union both datasets together.

You can follow a similar process for other schema changes as well:

__If a column that is used in a downstream job is removed__, you can either remove the dependency on that column or fill in the newer versions with dummy fields.

__If a column's data type changes__ you can cast the values in either the old or new versions to match.


### If we want to change the output schema for one of our jobs

While we are still actively developing and regularly changing our output schemas, it's easier to keep the version of the data the same.
When the change has been merged into main, any datasets that are affected by the schema changes would need to be deleted from S3 and then the full pipeline would need to be run to regenerate all the data.
Glue jobs should always be written in a way that they can regenerate a full dataset depending on what has already been processed.

Once the schema is more static and other people or applications depend on the data that is produced then versioning should be used when changing the schema of the output data.
Depending on how and where the data is being used, a similar method to what is outlined above could be used.

## Adding Data quality tests into the pipeline

- Where these would live in the pipeline and how they would fail it
- How to use PyDeequ, link to documentation & example
- How these could be use to create an E2E integration test.
