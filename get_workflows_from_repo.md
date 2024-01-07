# Getting a Page of Workflows from a GitHub Repo

File Name | `DataMining_Project.ipynb`, `1_Functions/pull_from_github.py`
---|---
Function Call | get_workflows_from_repo(token, user_name, name_repo, page_nb)
What the Function Does | Pulls the requested page of [workflow runs](https://docs.github.com/fr/rest/actions/workflow-runs?apiVersion=2022-11-28#list-workflow-runs-for-a-repository).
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
`page_nb` | Integer | Number of page to pull (pages defined as having 100 on each)

## Outputs: 

Pandas dataframe with up to 100 rows and 35 columns.
