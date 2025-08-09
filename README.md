# oddball-code-challenge-repo-1754703140259

# The DevOps Challenge

## Problem Description

You are tasked with creating a Continuous Integration/Continuous Deployment (CI/CD) pipeline for a simple web application. The application should be deployed on an AWS environment and the pipeline should be automated using GitHub Actions. This pipeline should include automated testing, building, and deployment of the application.

## Requirements

1. Set up a simple web application on a GitHub repository.
2. Create a CI/CD pipeline using GitHub Actions that triggers on every push to the master branch.
3. The pipeline should include the following stages:
    - Run unit tests
    - Build Docker image
    - Push Docker image to AWS ECR
    - Deploy the application to AWS ECS
4. The AWS environment should include necessary services like ECS, S3, RDS, and Lambda.
5. Use Terraform to define and provide data center infrastructure.
6. Document the whole process in the README.md file of the repository.

## Technical Specifications

- Languages: Python, JavaScript
- Infrastructure as Code (IaC): Terraform
- CI/CD: GitHub Actions
- Cloud: AWS (ECS, S3, RDS, Lambda)
- Containerization: Docker
- Version Control: Git

## Evaluation Criteria

- Successfully setup of a functioning web application and its associated AWS environment.
- Proper implementation of the CI/CD pipeline with GitHub Actions.
- Effective use of Terraform for infrastructure creation and management.
- Proper documentation of the entire process, including the setup of the application, creation of the CI/CD pipeline, and the use of Terraform.
- Adherence to best practices for DevOps, CI/CD, and AWS usage.
- The code should be clean, readable, and well-organized.

## Submission Instructions

1. Fork this GitHub repository.
2. Complete the coding challenge according to the provided specifications and requirements.
3. Update the README.md file explaining your process, decisions, and how to run the application.
4. Create a pull request to submit your solution.
5. Email us the link to your pull request.

Remember, the main goal of this challenge is to assess your DevOps skills, including your ability to create and manage CI/CD pipelines, your familiarity with AWS and Terraform, and your ability to document and explain your work. Good luck!