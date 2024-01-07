# Getting all Jobs from a GitHub Run

File Name | `DataMining_Project.ipynb`, `1_Functions/pull_from_github.py`
---|---
Function Call | get_jobs_from_run(token, username, name_repo, df_runs)
What the Function Does | Pulls all the [jobs](https://docs.github.com/fr/rest/actions/workflow-jobs?apiVersion=2022-11-28#get-a-job-for-a-workflow-run) from a workflow run.
Imports | N/A
Sources | N/A
Calls | N/A
Generates | N/A

## Inputs:

Input | Type | Definition
---|---|---
`token` | String | GitHub token which gives access to GitHub API
`user_name` | String | Username of target repo's owner
`name_repo` | String | Name of target repo
`df_runs` | DataFrame | Dataframe output with column `id` which has workflow runs from target repo

## Outputs: 

Pandas dataframe with a row for each job and 23 columns.
