# Azure DevOps Interview Preparation

> Priority legend: 🔴 HIGH — frequently asked | 🟡 MEDIUM — commonly asked | 🟢 LOW — occasionally asked

---

## Table of Contents

1. [Azure DevOps Overview](#1-azure-devops-overview)
2. [Azure Repos](#2-azure-repos)
3. [Azure Pipelines — CI/CD](#3-azure-pipelines--cicd)
4. [Azure Boards](#4-azure-boards)
5. [Azure Artifacts](#5-azure-artifacts)
6. [Azure Test Plans](#6-azure-test-plans)
7. [YAML Pipelines](#7-yaml-pipelines)
8. [Agents & Agent Pools](#8-agents--agent-pools)
9. [Service Connections & Environments](#9-service-connections--environments)
10. [Security & Permissions](#10-security--permissions)
11. [Branching Strategies & Git Workflows](#11-branching-strategies--git-workflows)
12. [Infrastructure as Code (IaC) with Azure DevOps](#12-infrastructure-as-code-iac-with-azure-devops)
13. [Docker & Containers in Azure DevOps](#13-docker--containers-in-azure-devops)
14. [Kubernetes & AKS Integration](#14-kubernetes--aks-integration)
15. [Monitoring, Dashboards & Reporting](#15-monitoring-dashboards--reporting)
16. [Azure DevOps REST API & CLI](#16-azure-devops-rest-api--cli)
17. [Best Practices & Scenarios](#17-best-practices--scenarios)

---

## 1. Azure DevOps Overview

### Topics
- Azure DevOps Services vs Azure DevOps Server (on-premises)
- Five core services: Boards, Repos, Pipelines, Test Plans, Artifacts
- Organization, Project, and Team hierarchy
- Comparison with competing tools (GitHub Actions, Jenkins, GitLab CI)

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | What is Azure DevOps and what are its five main services? | 🔴 HIGH |
| 2 | What is the difference between Azure DevOps Services and Azure DevOps Server? | 🔴 HIGH |
| 3 | How is Azure DevOps different from GitHub Actions? When would you choose one over the other? | 🔴 HIGH |
| 4 | What is an Azure DevOps Organization, and how does it relate to Projects and Teams? | 🟡 MEDIUM |
| 5 | How do you migrate from Jenkins to Azure DevOps Pipelines? | 🟡 MEDIUM |
| 6 | What is the pricing model for Azure DevOps Services? | 🟢 LOW |
| 7 | Can you integrate Azure DevOps with third-party tools? Give examples. | 🟡 MEDIUM |

---

## 2. Azure Repos

### Topics
- Git vs Team Foundation Version Control (TFVC)
- Repositories, branches, commits, pull requests
- Branch policies and protection rules
- Code review process
- Forks and external contributions
- Import/export repositories

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | What is the difference between Git and TFVC in Azure Repos? | 🔴 HIGH |
| 2 | What are branch policies and why are they important? | 🔴 HIGH |
| 3 | How do you enforce code reviews before merging to main? | 🔴 HIGH |
| 4 | What is the difference between a merge commit, squash merge, and rebase merge in Azure Repos? | 🔴 HIGH |
| 5 | How do you set up branch policies to require a minimum number of reviewers? | 🟡 MEDIUM |
| 6 | What is the purpose of a build validation policy on a branch? | 🟡 MEDIUM |
| 7 | How do you handle large binary files in Azure Repos? (Git LFS) | 🟢 LOW |
| 8 | How do you clone a repository that requires authentication in a pipeline? | 🟡 MEDIUM |
| 9 | What is a fork in Azure Repos and how does it differ from a branch? | 🟡 MEDIUM |
| 10 | How do you tag a commit and what are annotated vs lightweight tags? | 🟢 LOW |

---

## 3. Azure Pipelines — CI/CD

### Topics
- Classic (GUI) vs YAML pipelines
- Continuous Integration (CI) vs Continuous Delivery (CD) vs Continuous Deployment
- Stages, Jobs, Steps, Tasks
- Pipeline triggers: CI triggers, PR triggers, scheduled triggers
- Artifacts, publish, and download
- Pipeline variables and variable groups
- Approvals and gates
- Deployment strategies: rolling, canary, blue-green

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | What is the difference between CI and CD? | 🔴 HIGH |
| 2 | What is the difference between a Stage, Job, and Step in Azure Pipelines? | 🔴 HIGH |
| 3 | What is the difference between Classic pipelines and YAML pipelines? Which do you prefer and why? | 🔴 HIGH |
| 4 | How do you trigger a pipeline automatically on a pull request? | 🔴 HIGH |
| 5 | How do you pass variables between stages in an Azure Pipeline? | 🔴 HIGH |
| 6 | What are pipeline artifacts and how do they differ from Azure Artifacts? | 🔴 HIGH |
| 7 | Explain blue-green deployment and how you would implement it in Azure Pipelines. | 🔴 HIGH |
| 8 | What are deployment gates and when would you use them? | 🟡 MEDIUM |
| 9 | How do you implement a canary deployment strategy in Azure Pipelines? | 🟡 MEDIUM |
| 10 | What is the difference between `dependsOn` and `condition` in a YAML pipeline? | 🟡 MEDIUM |
| 11 | How do you run jobs in parallel in Azure Pipelines? | 🟡 MEDIUM |
| 12 | How do you publish and consume pipeline artifacts across stages? | 🟡 MEDIUM |
| 13 | What is a multi-stage pipeline and how do you design one? | 🔴 HIGH |
| 14 | How do you roll back a failed deployment in Azure Pipelines? | 🔴 HIGH |
| 15 | What happens if a stage fails — how do you configure retry or skip behavior? | 🟡 MEDIUM |
| 16 | How do you restrict a pipeline to only run on specific branches? | 🟡 MEDIUM |
| 17 | What is a release pipeline and how does it differ from a build pipeline? | 🔴 HIGH |

---

## 4. Azure Boards

### Topics
- Work items: Epic, Feature, User Story, Task, Bug
- Backlogs and sprints
- Kanban boards vs Scrum boards
- Queries and dashboards
- Process templates: Agile, Scrum, CMMI
- Linking work items to commits and PRs
- Area paths and iteration paths

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | What work item types are available in Azure Boards and how do they relate hierarchically? | 🔴 HIGH |
| 2 | What is the difference between the Agile, Scrum, and CMMI process templates? | 🔴 HIGH |
| 3 | How do you link a work item to a commit or pull request? | 🔴 HIGH |
| 4 | What is the difference between a Kanban board and a Sprint board? | 🟡 MEDIUM |
| 5 | How do you use area paths and iteration paths in Azure Boards? | 🟡 MEDIUM |
| 6 | How do you create and use queries in Azure Boards? | 🟡 MEDIUM |
| 7 | What is a definition of done and how do you enforce it in Azure Boards? | 🟡 MEDIUM |
| 8 | How do you track velocity and capacity in Azure Boards? | 🟢 LOW |
| 9 | How do you import work items in bulk into Azure Boards? | 🟢 LOW |
| 10 | What are tags in Azure Boards and how are they useful? | 🟢 LOW |

---

## 5. Azure Artifacts

### Topics
- Feed types: Maven, npm, NuGet, PyPI, Universal Packages
- Upstream sources and proxying
- Feed permissions and visibility
- Retaining and deleting packages
- Connecting to a feed from a pipeline

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | What is Azure Artifacts and what package formats does it support? | 🔴 HIGH |
| 2 | How do you publish a NuGet or npm package to an Azure Artifacts feed from a pipeline? | 🔴 HIGH |
| 3 | What are upstream sources in Azure Artifacts and why are they useful? | 🟡 MEDIUM |
| 4 | How do you control who can publish vs consume packages from a feed? | 🟡 MEDIUM |
| 5 | How do you version packages in Azure Artifacts? | 🟡 MEDIUM |
| 6 | What is the difference between a project-scoped feed and an organization-scoped feed? | 🟢 LOW |
| 7 | How do you use Azure Artifacts as a proxy for public registries (npm, PyPI)? | 🟢 LOW |

---

## 6. Azure Test Plans

### Topics
- Manual vs automated test cases
- Test suites and test plans
- Test configurations (environments)
- Running tests and capturing results
- Integration with Azure Pipelines

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | What is the difference between a Test Plan, Test Suite, and Test Case? | 🟡 MEDIUM |
| 2 | How do you integrate automated tests in Azure Pipelines with Azure Test Plans? | 🟡 MEDIUM |
| 3 | How do you track test results and bugs found during testing? | 🟡 MEDIUM |
| 4 | What is exploratory testing in Azure Test Plans? | 🟢 LOW |
| 5 | How do you report test coverage in Azure DevOps? | 🟢 LOW |

---

## 7. YAML Pipelines

### Topics
- Pipeline schema: `trigger`, `pool`, `variables`, `stages`, `jobs`, `steps`
- Templates: step templates, job templates, stage templates, variable templates
- Runtime expressions vs compile-time expressions
- `${{ }}` vs `$()` vs `variables[]`
- Conditions and filters
- Matrix strategy
- `extends` and template inheritance
- Reusable templates from other repositories

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | Write a basic YAML pipeline that builds and tests a Node.js application. | 🔴 HIGH |
| 2 | What is the difference between `${{ variables.name }}`, `$(variables.name)`, and `variables['name']` in YAML? | 🔴 HIGH |
| 3 | What are YAML pipeline templates and how do you use them? | 🔴 HIGH |
| 4 | How do you use a template from a different repository? | 🔴 HIGH |
| 5 | What is a matrix strategy in YAML pipelines? Give an example. | 🟡 MEDIUM |
| 6 | How do you conditionally run a step only on the main branch? | 🔴 HIGH |
| 7 | What is the `extends` keyword in YAML pipelines and how does it enforce security? | 🟡 MEDIUM |
| 8 | How do you pass parameters to a YAML template? | 🔴 HIGH |
| 9 | What is the difference between `parameters` and `variables` in YAML pipelines? | 🔴 HIGH |
| 10 | How do you output a variable from one job and consume it in another job? | 🔴 HIGH |
| 11 | What is `checkout: self` and when would you change it? | 🟡 MEDIUM |
| 12 | How do you configure a scheduled trigger in a YAML pipeline? | 🟡 MEDIUM |
| 13 | Explain `timeoutInMinutes` and `cancelTimeoutInMinutes` in pipeline jobs. | 🟢 LOW |
| 14 | What is the `pool` keyword and how do you target a specific agent pool or image? | 🔴 HIGH |

---

## 8. Agents & Agent Pools

### Topics
- Microsoft-hosted agents vs self-hosted agents
- Agent pools and agent capabilities
- Parallel jobs and concurrency limits
- Installing and registering a self-hosted agent
- Agent demands and capabilities matching
- Scale set agents (VMSS)

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | What is the difference between Microsoft-hosted and self-hosted agents? | 🔴 HIGH |
| 2 | When would you use a self-hosted agent over a Microsoft-hosted agent? | 🔴 HIGH |
| 3 | How do you install and register a self-hosted Windows/Linux agent? | 🔴 HIGH |
| 4 | What are agent capabilities and demands? How do you use them? | 🟡 MEDIUM |
| 5 | What is an agent pool and how do you control access to it? | 🟡 MEDIUM |
| 6 | What are scale set agents (VMSS-based) and when are they useful? | 🟡 MEDIUM |
| 7 | How do you troubleshoot a pipeline that is stuck waiting for an agent? | 🔴 HIGH |
| 8 | What is the maximum parallel job count on the free tier of Azure DevOps? | 🟢 LOW |
| 9 | How do you run a job on a container instead of directly on the agent? | 🟡 MEDIUM |
| 10 | What is an agent environment and how does it differ from an agent pool? | 🟡 MEDIUM |

---

## 9. Service Connections & Environments

### Topics
- Service connection types: Azure Resource Manager, Docker Registry, Kubernetes, GitHub, etc.
- Workload identity federation (OIDC) vs service principal
- Environment resources: VMs, Kubernetes namespaces
- Approvals and checks on environments
- Deployment history per environment

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | What is a service connection in Azure DevOps and why is it needed? | 🔴 HIGH |
| 2 | How do you create an Azure Resource Manager service connection? What are the two authentication methods? | 🔴 HIGH |
| 3 | What is workload identity federation (OIDC) for service connections and why is it preferred? | 🔴 HIGH |
| 4 | What are Azure DevOps Environments and how do they differ from deployment groups? | 🟡 MEDIUM |
| 5 | How do you add manual approval gates to an Environment? | 🔴 HIGH |
| 6 | What checks can you configure on an Environment before a deployment proceeds? | 🟡 MEDIUM |
| 7 | How do you target a Kubernetes namespace as an environment resource? | 🟡 MEDIUM |
| 8 | How do you restrict which pipelines can use a specific service connection? | 🟡 MEDIUM |

---

## 10. Security & Permissions

### Topics
- Organization, project, and object-level permissions
- Security groups and roles (Project Administrator, Build Administrator, etc.)
- Variable group secrets and Azure Key Vault integration
- Secrets in pipelines (masked variables)
- Protected resources: environments, service connections, variable groups, agent pools
- Approval policies and required reviewers

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | How do you store and use secrets in Azure Pipelines? | 🔴 HIGH |
| 2 | How do you integrate Azure Key Vault secrets into a pipeline? | 🔴 HIGH |
| 3 | What is the difference between a secret variable and a regular pipeline variable? | 🔴 HIGH |
| 4 | How do you prevent a forked PR from accessing your pipeline secrets? | 🔴 HIGH |
| 5 | What are protected resources in Azure DevOps? List some examples. | 🟡 MEDIUM |
| 6 | How do you manage permissions at the project vs organization level? | 🟡 MEDIUM |
| 7 | What is the principle of least privilege and how do you apply it in Azure DevOps? | 🟡 MEDIUM |
| 8 | How do you audit who made changes to a pipeline or service connection? | 🟢 LOW |
| 9 | What is a variable group and how do you link it to Azure Key Vault? | 🔴 HIGH |
| 10 | How do you require approvals from specific users before a secret is used? | 🟡 MEDIUM |

---

## 11. Branching Strategies & Git Workflows

### Topics
- Git Flow
- GitHub Flow
- Trunk-Based Development
- Release branching
- Feature flags
- Pull request workflows
- Conventional commits and semantic versioning

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | What branching strategy do you use and why? | 🔴 HIGH |
| 2 | What is the difference between Git Flow and Trunk-Based Development? | 🔴 HIGH |
| 3 | How does GitHub Flow differ from Git Flow? | 🟡 MEDIUM |
| 4 | How do you handle hotfixes in a Git Flow branching model? | 🟡 MEDIUM |
| 5 | What are feature flags and how do they enable trunk-based development? | 🟡 MEDIUM |
| 6 | How do you enforce commit message conventions in Azure DevOps? | 🟢 LOW |
| 7 | What is semantic versioning and how do you automate it in a pipeline? | 🟡 MEDIUM |
| 8 | How do you handle long-lived feature branches and prevent merge hell? | 🟡 MEDIUM |
| 9 | What is a cherry-pick and when should you use it? | 🟢 LOW |

---

## 12. Infrastructure as Code (IaC) with Azure DevOps

### Topics
- ARM templates vs Bicep vs Terraform
- Storing IaC in Azure Repos
- Running `terraform plan` and `terraform apply` in pipelines
- State file management (remote state in Azure Storage)
- Environment promotion (dev → staging → prod)
- Drift detection

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | How do you integrate Terraform with Azure Pipelines? | 🔴 HIGH |
| 2 | Where do you store Terraform state and why is remote state important? | 🔴 HIGH |
| 3 | How do you implement a pipeline that runs `terraform plan` on PR and `terraform apply` on merge? | 🔴 HIGH |
| 4 | What is the difference between ARM templates and Bicep? | 🟡 MEDIUM |
| 5 | How do you manage secrets required by Terraform (e.g., client secrets) in a pipeline? | 🔴 HIGH |
| 6 | How do you handle multiple environments (dev/staging/prod) with Terraform in Azure Pipelines? | 🔴 HIGH |
| 7 | What is Terraform workspace and when would you use it? | 🟡 MEDIUM |
| 8 | How do you detect and alert on infrastructure drift? | 🟡 MEDIUM |
| 9 | What is `terraform fmt`, `validate`, and `tflint` and where do they fit in a pipeline? | 🟡 MEDIUM |

---

## 13. Docker & Containers in Azure DevOps

### Topics
- Building Docker images in a pipeline
- Docker Hub vs Azure Container Registry (ACR)
- Multi-stage Docker builds
- Pushing and pulling images with authentication
- Image tagging strategies (git SHA, semver, latest)
- Container jobs in pipelines
- Security scanning (Trivy, Aqua, Defender for Containers)

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | How do you build and push a Docker image to ACR in an Azure Pipeline? | 🔴 HIGH |
| 2 | What is a multi-stage Docker build and why is it beneficial? | 🔴 HIGH |
| 3 | How do you tag Docker images in a CI pipeline? What tagging strategy do you use? | 🔴 HIGH |
| 4 | How do you authenticate to ACR from an Azure Pipeline without storing credentials as plain text? | 🔴 HIGH |
| 5 | What is a Docker service connection in Azure DevOps? | 🟡 MEDIUM |
| 6 | How do you run a container as the build agent environment (container jobs)? | 🟡 MEDIUM |
| 7 | How do you scan a Docker image for vulnerabilities in a pipeline? | 🟡 MEDIUM |
| 8 | What is the difference between `docker build` and `BuildKit`? | 🟢 LOW |
| 9 | How do you handle Docker layer caching in a hosted agent pipeline? | 🟡 MEDIUM |
| 10 | How do you use Docker Compose in an Azure Pipeline for integration testing? | 🟡 MEDIUM |

---

## 14. Kubernetes & AKS Integration

### Topics
- Deploying to AKS from Azure Pipelines
- Kubernetes service connection
- `kubectl` and `helm` tasks
- Rolling updates, canary, and blue-green on AKS
- GitOps with Flux or ArgoCD
- Namespace-based environment isolation

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | How do you deploy a containerized application to AKS using Azure Pipelines? | 🔴 HIGH |
| 2 | What is a Kubernetes environment resource in Azure DevOps? | 🔴 HIGH |
| 3 | How do you implement a canary deployment to AKS in a YAML pipeline? | 🔴 HIGH |
| 4 | How do you use Helm charts in an Azure Pipeline deployment? | 🔴 HIGH |
| 5 | What is GitOps and how does it differ from push-based deployments? | 🟡 MEDIUM |
| 6 | How do you roll back a failed Kubernetes deployment from a pipeline? | 🟡 MEDIUM |
| 7 | How do you manage Kubernetes secrets securely when deploying via Azure Pipelines? | 🔴 HIGH |
| 8 | What is the `KubernetesManifest` task and what deployment strategies does it support? | 🟡 MEDIUM |
| 9 | How do you enforce that only images from your ACR are deployed to AKS? | 🟡 MEDIUM |
| 10 | How do you use namespace-based isolation for dev/staging/prod in AKS? | 🟡 MEDIUM |

---

## 15. Monitoring, Dashboards & Reporting

### Topics
- Pipeline analytics and run history
- Test result dashboards
- Custom dashboards and widgets
- Integration with Azure Monitor / Application Insights
- Service hooks and notifications
- Deployment frequency, lead time, MTTR (DORA metrics)

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | How do you set up notifications for failed builds in Azure DevOps? | 🟡 MEDIUM |
| 2 | What are DORA metrics and can you track them in Azure DevOps? | 🟡 MEDIUM |
| 3 | How do you create a custom dashboard in Azure DevOps? | 🟢 LOW |
| 4 | How do you use service hooks to notify a Teams or Slack channel on pipeline events? | 🟡 MEDIUM |
| 5 | How do you view test trends and flaky test analysis in Azure Pipelines? | 🟢 LOW |
| 6 | How do you integrate Azure Pipelines with Application Insights for release annotations? | 🟢 LOW |

---

## 16. Azure DevOps REST API & CLI

### Topics
- Azure DevOps REST API endpoints
- `az devops` CLI (Azure CLI extension)
- Personal Access Tokens (PAT)
- Automating work item creation, pipeline triggering, etc.

### Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | How do you trigger a pipeline programmatically using the Azure DevOps REST API? | 🟡 MEDIUM |
| 2 | What is a Personal Access Token (PAT) and what are its security risks? | 🟡 MEDIUM |
| 3 | How do you use the `az devops` CLI to create a pipeline or work item? | 🟢 LOW |
| 4 | How do you query pipeline run results using the REST API? | 🟢 LOW |
| 5 | How do you automate the creation of Azure DevOps projects and repositories? | 🟢 LOW |

---

## 17. Best Practices & Scenarios

### Scenario-Based Interview Questions

| # | Question | Priority |
|---|----------|----------|
| 1 | Your pipeline takes 45 minutes to run. How do you reduce build time? | 🔴 HIGH |
| 2 | A developer pushed directly to main, bypassing the PR process. How do you prevent this? | 🔴 HIGH |
| 3 | A deployment to production fails. Walk me through your rollback strategy. | 🔴 HIGH |
| 4 | How do you design a pipeline that deploys to dev automatically, staging on approval, and prod on a second approval? | 🔴 HIGH |
| 5 | How do you prevent secrets from being printed in pipeline logs? | 🔴 HIGH |
| 6 | Your team is moving from Jenkins to Azure Pipelines. What is your migration strategy? | 🟡 MEDIUM |
| 7 | How do you enforce that every deployment is traceable to a work item and a PR? | 🟡 MEDIUM |
| 8 | How do you handle a monorepo with 10 microservices in Azure Pipelines — do you build all or only changed ones? | 🔴 HIGH |
| 9 | Describe a pipeline design for zero-downtime deployments to a production Kubernetes cluster. | 🔴 HIGH |
| 10 | How do you implement policy-as-code in your Azure DevOps pipelines? | 🟡 MEDIUM |
| 11 | How would you detect if someone has tampered with your pipeline YAML? | 🟡 MEDIUM |
| 12 | A new microservice needs its own CI/CD. How do you onboard it without duplicating pipeline YAML? | 🔴 HIGH |
| 13 | How do you implement environment-specific configuration management in pipelines? | 🔴 HIGH |
| 14 | How do you ensure compliance: every production deployment must pass a security scan? | 🟡 MEDIUM |
| 15 | Your pipeline consumes 5 parallel jobs but you only have 2 licenses. How do you optimize? | 🟡 MEDIUM |

---

## Quick Reference: Most Asked Topics (HIGH Priority Summary)

| Topic Area | Key Concepts Interviewers Focus On |
|---|---|
| YAML Pipelines | Stages/Jobs/Steps, variables, templates, conditions, `extends` |
| CI/CD Design | Multi-stage pipelines, approvals, rollback, artifact promotion |
| Branching | Git Flow vs Trunk-Based, branch policies, PR workflows |
| Secrets & Security | Key Vault integration, protected resources, secret masking |
| Docker in Pipelines | ACR push/pull, multi-stage builds, image tagging |
| Kubernetes/AKS | Canary deployments, Helm, KubernetesManifest task |
| Agents | Self-hosted vs Microsoft-hosted, VMSS scale sets |
| Service Connections | OIDC/Workload identity, ARM connections |
| Terraform in Pipelines | Remote state, plan/apply stages, env promotion |
| Scenario Questions | Reducing build time, zero-downtime deployments, monorepos |
