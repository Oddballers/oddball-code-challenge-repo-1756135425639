# oddball-code-challenge-repo-1756135425639

# Coding Challenge

## Problem Description
Welcome to your coding challenge, aspiring DevOps Engineer! In this challenge, you will work on automating the deployment of a sample web application using CI/CD practices. The goal is to create a system that will automatically build, test, and deploy the application to an AWS environment using GitHub Actions, Terraform, and Docker. 

Your task is to identify and fix bugs in the provided starter code files, implement the CI/CD pipeline, and ensure the application is deployed successfully. This challenge is designed to test your skills in automation, infrastructure as code (IaC), and continuous integration/deployment.

## Requirements
- Read and understand the provided starter code files.
- Identify and fix any bugs present in the code.
- Set up a GitHub Actions workflow that builds the Docker image, runs tests, and deploys to AWS using Terraform.
- Document your process and any decisions you make along the way.
- Ensure the application is deployed correctly and verify its functionality.

## Technical Specifications
1. **Starter Code Files**:
   - `Dockerfile`: Defines the Docker image for the web application.
   - `main.tf`: Terraform configuration file for setting up AWS resources.
   - `deploy.yml`: GitHub Actions workflow file for CI/CD.
   - `app.py`: A simple Flask application to be deployed.

2. **Technologies**:
   - GitHub Actions for CI/CD.
   - Docker for containerization.
   - Terraform for infrastructure as code.
   - AWS for hosting the application (ECS, S3, etc.).

3. **Environment**:
   - You can assume you have access to an AWS account and necessary permissions to create resources.
   - Set up GitHub repository for version control.

4. **Sample Code Files**:

### `Dockerfile`
```dockerfile
FROM python:3.8-slim

WORKDIR /app

COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

### `main.tf`
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_s3_bucket" "app_bucket" {
  bucket = "my-app-bucket-unique"
}

resource "aws_ecs_cluster" "app_cluster" {
  name = "my-app-cluster"
}

resource "aws_ecs_task_definition" "app_task" {
  family                   = "my-app-task"
  container_definitions    = jsonencode([{
    name      = "my-app"
    image     = "my-docker-image:latest"
    cpu       = 256
    memory    = 512
    essential = true
  }])
}
```

### `deploy.yml`
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Build Docker Image
        run: docker build -t my-docker-image .

      - name: Run Tests
        run: docker run my-docker-image pytest

      - name: Deploy to AWS
        run: terraform apply -auto-approve
```

### `app.py`
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello, World!"

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=80)
```

## Evaluation Criteria
- **Functionality**: The application should be successfully built, tested, and deployed.
- **Code Quality**: Clean, well-structured, and documented code.
- **Bug Fixes**: All identified bugs should be resolved.
- **CI/CD Implementation**: The GitHub Actions workflow should function correctly.
- **Documentation**: Clear documentation of your process and any assumptions made.

## Submission Instructions
1. Fork the provided GitHub repository containing the starter code files.
2. Make your changes and ensure everything works as expected.
3. Push your changes to your forked repository.
4. Submit a pull request to the original repository.
5. Include a brief explanation of your approach and any challenges you encountered.

Good luck, and we look forward to seeing your solution!