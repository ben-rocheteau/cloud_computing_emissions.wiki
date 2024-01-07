# Getting all Jobs from a GitHub Run

File Name | `DataMining_Project.ipynb`, `1_Functions/get_carbon_estimates.py`
---|---
Function Call | get_co2_emissions_from_jobs(df_jobs)
What the Function Does | Gets carbon emission estimates for a workflow's [jobs](https://docs.github.com/fr/rest/actions/workflow-jobs?apiVersion=2022-11-28#get-a-job-for-a-workflow-run) using the [Climatiq API](https://www.climatiq.io/). 
Imports | N/A
Sources | N/A
Calls | N/A
Generates | N/A

## Inputs:

Input | Type | Definition
---|---|---
`df_jobs` | DataFrame | Dataframe of a GitHub repo's jobs.

## Outputs: 

Pandas dataframe with a row for each job and a carbon estimate.
