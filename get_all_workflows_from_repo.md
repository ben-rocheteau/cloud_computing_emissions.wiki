# Getting all Workflows from a GitHub Repo

File Name | `DataMining_Project.ipynb`, `1_Functions/get_carbon_estimates.py`
---|---
Function Call | get_all_workflows_from_repo(token, user_name, name_repo)
What the Function Does | Pulls all GitHub Actions from repo.
Imports | N/A
Sources | N/A
Calls | [[get_workflows_from_repo]]
Generates | N/A

## Inputs:

Input | Type | Definition
---|---|---
`token` | String | GitHub token which gives access to GitHub API
`user_name` | String | Username of target repo's owner
`name_repo` | String | Name of target repo

## Outputs: 

Pandas dataframe with a row for each action in repo and 35 columns.
