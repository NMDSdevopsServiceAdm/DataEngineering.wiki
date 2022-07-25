An Architectural Decision (AD) is a software design choice that addresses a functional or non-functional requirement that is architecturally significant. An Architecturally Significant Requirement (ASR) is a requirement that has a measurable effect on a software system’s architecture and quality. An Architectural Decision Record (ADR) captures a single AD, such as often done when writing personal notes or meeting minutes; the collection of ADRs created and maintained in a project constitute its decision log. All these are within the topic of Architectural Knowledge Management (AKM). -- <cite>[adr.github.io][1]<cite>

<details>
  <summary>Template</summary>
  
  # Title
  Date: 

  ## Status
  What is the status, such as proposed, accepted, rejected, deprecated, superseded, etc.?

  ## Context
  What is the issue that we're seeing that is motivating this decision or change?

  ## Decision
  What is the change that we're proposing and/or doing?

  ## Consequences
  What becomes easier or more difficult to do because of this change?

</details>


<details>
  <summary>Modelling at worker level - 07/02/2022</summary>
  
  # Modelling at worker level
  Date: 07/02/2022

  ## Status
  Accepted

  ## Context
  We will need to estimate the ethnicity (etc) breakdown of the overall workforce. We will be estimating the number of jobs at CQC providers at establishment level. Some establishments will have full coverage in ASC-WDS, some partial coverage and some will not have any data in ASC-WDS.
  Full coverage - use the data we have.
  Zero coverage - all workers in an establishment will be treated the same, so it doesn't matter whether we estimate ethnicity at worker or establishment level as the outputs will be the same.
  Partial coverage - we intend to use the information we have for those in ASC-WDS, and estimate the outcome for those not in ASC-WDS. For this to be possible, we need to distinguish between those workers in ASC-WDS and those not in ASC-WDS, so worker level appears to be the way to go


  ## Decision
  Create an entry for every worker.
  If we have an entry in ASC-WDS, use that information to populate the entry.
  If we don't have an entry in ASCWDS then model ethnicity.

  ## Consequences
  This will also provide us with more flexibility going forwards, as we are inputting values at the lowest split 

</details>


<details>
  <summary>PIR Data Source to Use - 24/06/2022</summary>
  
  # PIR Data Source to Use
  Date: 24/06/2022 (Updated: 13/07/2022)

  ## Status
  Accepted

  ## Context
  We need to estimate jobs.

  ## Decision
  pir-employees dataset includes number of employees which is a good estimate for number of jobs.
  pir dataset includes service users which is less useful than number employees when estimating number of jobs.
  Use pir-employees dataset in all instances.  
  
  Update: The dataset is to be renamed to pir instead of pir_employees as we won’t be using the original pir dataset.

  ## Consequences
  A much more accurate representation on the number of jobs in the sector.
  The pir dataset we received was a one-off dataset where the pir-employees dataset is repeatable and likely to be the dataset we receive going forwards.

</details>


<details>
<summary>Partitioning data outputs - 13/07/2022</summary>

# Partitioning data outputs

Date: 13/07/2022

## Status

Accepted

## Context

We are taking an approach where we append new data created instead of overwriting data, meaning we have an ever-increasing dataset. As the data in the platform grows, accessing this data will become slower, which in turn will cause higher costs when running jobs against the datasets.

## Decision

Based on how we use the data, we have 3 different partitions to juggle data needed for the job to run and not preprocess data where possible.

- Our datasets from other domains (eg. ASCWDS, CQC) are already partitioned by year, month, day and import_date. So we’re leaving this structure as is. The file structure looks like `year=2022/month=03/day=01/import_date=20220301/part-01-56787.parquet`.
- Jobs that run processing on these datasets (cleaning,  joining etc) will be partitioned by snapshot_year, snapshot_month and snapshot_day. The snapshot date is linked to the import_dates of the incoming data. For a given snapshot, a datasets corresponding import_date is the closest date either on or before the snapshot date. Jobs that output data partitioned by snapshot_date should only process snapshots since their last run to avoid duplicating data and cut down on the costs of running the jobs by only processing new data. The file structure looks like `snapshot_year=2022/snapshot_month=03/snapshot_day=01/part-01-56787.parquet`.
- Jobs that depend on all snapshots of data (e.g. to make predictions) will be partitioned by a run date. These will run across all the data every time they run as newer data could affect predictions made for older data. When querying or using this data as a source you should always use the data from the most recent run date as each run date will contain a full dataset containing all snapshots. The file structure looks like  `run_year=2022/run_month=03/run_day=01/part-01-56787.parquet`

## Consequences

- Having 3 different partition keys that mean different things is a little confusing to people joining the project.
- When reading in data partitioned by run date, we will need to filter the data to get the most recent dataset.
- For those jobs storing snapshots of data, we can quickly process only the new snapshots since the last run, based in the source datasets.

</details>

<details>
<summary>Aggreagting exploded columns - 25/07/2022</summary>

# Aggreagting exploded columns to produce human-readable data

Date: 25/07/2022

## Status

Accepted

## Context

Currently, the SfC data analysis team is receiving the data in an exploded format - single categorical columns expanded into multiple columns represented by dummy variables (1/0).

For example, we could have a row of data with the values `staff1 | yes | no | yes` which indicates that the person this row relates to (staff 1) has attended courses 1 and 3.

However, this format is not easily readable by humans (but is optimal for machines) as it results in a very large number of columns that on a row-by-row basis mostly don't hold any information.

## Decision
To make it easier to explore the data, and make sure that any prep is performed appropriately, we convert these multiple columns into a single column, which is simpler to view and comprehend.
By reformatting this data in a meaningful way, regrouping columns and replacing dummy variables with meaningful values, SfC staff will be able to query the database and return human-readable results that are far more conducive to quick-fire reporting. 

For the previous example, the data would look like `staff1 | [course1, course3]`.

When the data is needed to build features for models (either training models or running models on the full dataset), it needs to be converted back into the original format - re-expanding the columns. This is relatively straightforward and made quicker by the engineer/scientist having a clear understanding of what the data represents. 

</details>

[1]: https://adr.github.io/





