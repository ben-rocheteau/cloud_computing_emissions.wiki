## Getting Estimates

To get estimates for the carbon emissions of a repo, we go through the following steps: 

1. Get a list of the repo's jobs
     1. We get a list of the repo's workflows using [[get_all_workflows_from_repo]], which interfaces with the [GitHub REST API](https://docs.github.com/en/rest?apiVersion=2022-11-28). 
     2. We get a list of jobs using [[get_jobs_from_run]]
2. Get an carbon estimate for each job
     1. We input the list of jobs we got in step 1.2 into the [Climatiq API](https://www.climatiq.io/docs)
3. We sum these estimates to get our estimated carbon emission for the repo. 

## Important notes: 

- These are only estimates, and as such should be considered with a grain of caution. 
- We do not know the exact emplacements of the GitHub servers, and so made the assumption that they are situated in the US Pacific-West. 