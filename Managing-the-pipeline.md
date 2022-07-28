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


## Error Notifications on pipeline failure

- Overview of Architecture
- How to subscribe to notifications

## Handling changes to schema

- for incoming data - if fields are added that we don't care about this doesn't matter. If we want to select the fields then will need to add a new version and fill the old versions with dummy fields. If removing a field that we select need to fill in the newer versions with dummy fields. If data type changes, need to cast either old or new versions. Link to where we are doing this in prepare workers

- For data we produce - While we are still actively developing and regularly changing our output schemas, would keep the same version of data. Once it is more static and other things possibly depend on the data then we can start verisoning and handling the different versions in a similar way as before.

## Adding Data quality tests into the pipeline

- Where these would live in the pipeline and how they would fail it
- How to use PyDeequ, link to documentation & example
- How these could be use to create an E2E integration test.
