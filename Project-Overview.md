The goal of this project is to try and create a tool to easily get carbon estimates for GitHub Actions, by automatically pulling repositories' actions using the [GitHub REST API](https://docs.github.com/en/rest?apiVersion=2022-11-28), and getting estimates for their carbon emissions using the [Climatiq API](https://www.climatiq.io/docs)

# CI/CD

CI/CD stands for continuous integration / continuous deployment, which is the modern practice of making small updates to code overtime, having an automated build and test setup make sure that these changes are good to be merged into the existing code, and rolling out these changes as they are made. 

# GitHub Actions

> GitHub Actions is a continuous integration and continuous delivery (CI/CD) platform that allows you to automate your build, test, and deployment pipeline. You can create workflows that build and test every pull request to your repository, or deploy merged pull requests to production.
([GitHub Actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions#overview))

A lot of big projects implement their CI/CD structure on GitHub via GitHub Actions, meaning that the computational cost of the CI/CD framework is handled by GitHub's cloud computing services. Our project is centered on estimating the carbon cost of these computations, in an effort to sensibilise developers to the true cost of cloud computing. 

# Climatiq

Climatiq is a company specializing in the carbon estimation of online processes, and make their expertise available through their API, which lets us automatically get estimations from their models. 