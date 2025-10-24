# Jenkins CI/CD Pipeline for Node.js App to AWS ECS Fargate

This project demonstrates how to create a complete CI/CD pipeline using Jenkins to build, containerize, and deploy a simple Node.js application to AWS ECS using Fargate.

## Project Overview

- The app is a basic Node.js Express server.
- Docker is used to containerize the app.
- Jenkins pipeline automates building and pushing the Docker image to Amazon ECR.
- Jenkins triggers an update of the AWS ECS Fargate service to deploy the new image.
- No server management is needed as Fargate handles container orchestration.

### Prerequisites

- Jenkins installed with Docker Pipeline and AWS CLI available
- AWS IAM user with permissions for ECR and ECS operations
- AWS CLI configured on Jenkins node or agent
- Amazon ECR repository created
- Amazon ECS cluster and service configured with Fargate

### AWS Setup

1. Create an ECR repository:

```bash
aws ecr create-repository --repository-name your-ecr-repo-name --region your-region