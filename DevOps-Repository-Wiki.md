****# Welcome to the devops-engineering wiki!****

This wiki provides essential information about our project. Feel free to explore the different sections and pages.

**# Continuous Integration (CI)**
Our CI pipeline is responsible for automating the build and testing process every time changes are made to the codebase. We use Jenkins as our CI server and define our build steps in a Jenkinsfile located at the root of the repository.

**# Continuous Deployment (CD)**
Our CD pipeline automates the deployment process to various environments such as development, staging, and production. We use Ansible for infrastructure provisioning and deployment.

**# Infrastructure as Code (IaC)**
We manage our infrastructure using Terraform, which allows us to define our cloud resources in code. Our infrastructure code is located in the terraform/ directory.