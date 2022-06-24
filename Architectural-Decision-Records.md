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
  
  # Modelling at worker level
  Date: 24/06/2022

  ## Status
  Accepted

  ## Context
  We need to estimate jobs.

  ## Decision
  pir-employees dataset includes number of employees which is a good estimate for number of jobs.
  pir dataset includes service users which is less useful than number employees when estimating number of jobs.
  Use pir-employees dataset in all instances.  

  ## Consequences
  A much more accurate representation on the number of jobs in the sector.
  The pir dataset we received was a one-off dataset where the pir-employees dataset is repeatable and likely to be the dataset we receive going forwards.

</details>






[1]: https://adr.github.io/





