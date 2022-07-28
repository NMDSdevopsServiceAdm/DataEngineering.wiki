# Managing the pipeline

## Step functions
 
- What are they
- Link to documentation
- What ones we have

### How to schedule step functions

- How to
- Link to example
- documentation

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
