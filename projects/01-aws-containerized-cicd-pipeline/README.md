# Project 01 - AWS Containerized CI/CD Pipeline

## Overview

This project demonstrates the design and implementation of a production-inspired CI/CD pipeline for a Dockerized React application on AWS.

The deployment pipeline was initially based on Elastic Beanstalk ZIP deployments. It was later migrated to use Amazon Elastic Container Registry (ECR), enabling Elastic Beanstalk to deploy immutable Docker images instead of building containers from source code.

---

## Objective

Build an automated CI/CD pipeline that:

* Validates code changes through Continuous Integration (CI)
* Builds production-ready Docker images
* Stores images in Amazon ECR
* Deploys immutable Docker images to AWS Elastic Beanstalk using GitHub Actions

---

## Architecture

![GitHub Actions](images/project-architecture.png)

```text
Feature Branch
      │
      ▼
GitHub Actions (CI)
      │
      ▼
Build Test Image
      │
      ▼
Run Tests
      │
      ▼
Pull Request
      │
      ▼
Merge to main
      │
      ▼
GitHub Actions (CD)
      │
      ▼
Build Production Docker Image
      │
      ▼
Push Image to Amazon ECR
      │
      ▼
Generate Dockerrun.aws.json
      │
      ▼
Deploy to Elastic Beanstalk
      │
      ▼
EC2 pulls image from ECR
      │
      ▼
Application Running
```
---

## Screenshots

### GitHub Actions Pipeline

![GitHub Actions](images/github-actions.png)

### Amazon ECR Repository

![Amazon ECR](images/ecr.png)

### Elastic Beanstalk Environment

![Elastic Beanstalk](images/elasticbeanstalk.png)

### Running Application

![Application](images/application.png)

## Technologies Used

* Git & GitHub
* GitHub Actions
* Docker
* Docker Multi-stage Builds
* Amazon Elastic Container Registry (ECR)
* AWS Elastic Beanstalk
* AWS IAM
* Nginx
* React

---

## CI/CD Workflow

### Continuous Integration (CI)

Triggered on:

* Push to feature branches
* Pull Requests targeting `main`

Pipeline:

* Build Docker test image
* Execute automated tests

---

### Continuous Deployment (CD)

Triggered on:

* Push to `main`

Pipeline:

* Build production Docker image
* Tag image using the Git commit SHA
* Push image to Amazon ECR
* Generate `Dockerrun.aws.json`
* Deploy to Elastic Beanstalk

---

## Key Improvements

Compared to the initial implementation, the deployment pipeline was enhanced by:

* Separating CI and CD workflows
* Replacing ZIP-based deployments with Docker image deployments
* Using Amazon ECR as the container registry
* Implementing immutable deployments using Git commit SHA tags
* Dynamically generating `Dockerrun.aws.json`
* Configuring IAM permissions for secure ECR access

---

## Challenges

* Understanding Elastic Beanstalk Docker deployment models
* Configuring IAM permissions for GitHub Actions and EC2
* Migrating from source-based deployments to image-based deployments
* Implementing immutable Docker image deployments

---

## Skills Demonstrated

* CI/CD Pipeline Design
* GitHub Actions
* Docker
* Docker Multi-stage Builds
* Amazon ECR
* Elastic Beanstalk
* IAM Roles & Policies
* Git Branching Strategy
* Containerized Deployments
* Immutable Deployment Strategy

---

## Future Improvements

* Replace AWS access keys with GitHub OIDC authentication
* Provision infrastructure using Terraform
* Implement Blue/Green deployments
* Add automated smoke tests after deployment
* Migrate the application to Amazon ECS

---

## Source Code
The complete source code for this project is available here:

> https://github.com/ananthu-sunil/aws-containerized-cicd-pipeline

---

## Outcome

Successfully designed and implemented an automated containerized deployment pipeline using GitHub Actions, Docker, Amazon ECR, and AWS Elastic Beanstalk.

The project demonstrates modern CI/CD practices including automated testing, immutable Docker image deployments, and secure container delivery on AWS.
