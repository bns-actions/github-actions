# **GitHub Actions Interview Questions and Answers**

Here is a practical GitHub Actions interview preparation guide, from beginner to advanced, with DevOps real-world examples.

## **1. GitHub Actions fundamentals**

**Q1. What is GitHub Actions?**

GitHub Actions is a CI/CD automation platform that automates software workflows such as building, testing, deploying applications and provisioning infrastructure.

**Q2. What is a workflow?**

A workflow is an automated process defined in a YAML file inside:

```
.github/workflows/
```

**Q3. What is a workflow file extension?**

`.yml` or `.yaml`

**Q4. What is an event in GitHub Actions?**

An event triggers a workflow.

Examples:

- `push`
- `pull_request`
- `workflow_dispatch`
- `schedule`
- `release`

**Q5. What is a runner?**

A runner is the machine that executes GitHub Actions jobs.

Examples:

- `ubuntu-latest`
- `windows-latest`
- `macos-latest`
- Self-hosted runner

## **2. Jobs, steps and actions**

**Q6. What is a job?**

A job is a group of steps executed on the same runner.

**Q7. What is a step?**

A step is an individual task inside a job.

**Q8. What is an action?**

An action is a reusable unit of automation.

Example:

```
- name: Checkout code
  uses: actions/checkout@v5
```

**Q9. Difference between&#x20;**`run`**&#x20;and&#x20;**`uses`**?**

| `run`                   | `uses`                      |
| ----------------------- | --------------------------- |
| Executes shell commands | Executes an action          |
| `run: npm test`         | `uses: actions/checkout@v5` |

**Q10. How do you execute jobs sequentially?**

Use `needs`.

```
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Build"

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploy"
```

## **3. Triggers and conditions**

**Q11. How do you trigger a workflow manually?**

```
on:
  workflow_dispatch:
```

**Q12. How do you trigger a workflow when code is pushed to main?**

```
on:
  push:
    branches:
      - main
```

**Q13. What is&#x20;**`pull_request`**?**

It triggers a workflow when a pull request event occurs.

**Q14. What is the purpose of&#x20;**`if`**?**

It controls whether a job or step should execute.

**Q15. Explain&#x20;**`success()`**,&#x20;**`failure()`**&#x20;and&#x20;**`always()`**.**

| Condition   | Purpose                                                                                        |
| ----------- | ---------------------------------------------------------------------------------------------- |
| `success()` | Previous steps succeeded                                                                       |
| `failure()` | A previous step or job failed                                                                  |
| `always()`  | Runs regardless of success or failure, subject to cancellation and other execution constraints |

## **4. Secrets and environment variables**

**Q16. What are GitHub Secrets?**

Secrets securely store sensitive values such as:

- AWS credentials
- Docker Hub tokens
- API keys
- Database passwords

**Q17. Where do you configure repository secrets?**

Repository → Settings → Secrets and variables → Actions.

**Q18. How do you access a secret?**

```
env:
  AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
```

**Q19. Difference between Secrets and Variables?**

| Secrets                           | Variables                   |
| --------------------------------- | --------------------------- |
| Sensitive information             | Non-sensitive configuration |
| Masked in logs in supported cases | Not masked by default       |
| `${{ secrets.NAME }}`             | `${{ vars.NAME }}`          |

**Q20. What is an environment in GitHub Actions?**

An environment represents a deployment target such as Development, Staging or Production. It can provide protection rules, approvals and environment-specific secrets.

## **5. Artifacts and caching**

**Q21. What are artifacts?**

Artifacts preserve workflow-generated files for later download or use by another job.

Example:

```
- uses: actions/upload-artifact@v4
  with:
    name: build-files
    path: dist/
```

**Q22. How do you download artifacts?**

```
- uses: actions/download-artifact@v4
  with:
    name: build-files
```

**Q23. What is caching?**

Caching stores reusable dependencies to reduce workflow execution time.

Example:

```
- uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
```

**Q24. Difference between artifact and cache?**

- Artifact: preserves build outputs and files.
- Cache: speeds up future workflow runs by reusing dependencies.

## **6. Docker and Kubernetes**

**Q25. How do you build a Docker image using GitHub Actions?**

```
- name: Build Docker image
  run: docker build -t myapp:latest .
```

**Q26. How do you push Docker images to Docker Hub?**

Use `docker/login-action` and `docker/build-push-action`.

**Q27. How can GitHub Actions deploy applications to Kubernetes?**

Typical workflow:

1. Build Docker image.
2. Push image to registry.
3. Configure Kubernetes access.
4. Update deployment.
5. Verify rollout.

Example:

```
kubectl set image deployment/myapp myapp=myapp:v2
kubectl rollout status deployment/myapp
```

## **7. Terraform and GitHub Actions**

**Q28. How do you integrate Terraform with GitHub Actions?**

Typical sequence:

```
Checkout
   ↓
Configure AWS credentials
   ↓
Setup Terraform
   ↓
terraform init
   ↓
terraform fmt -check
   ↓
terraform validate
   ↓
terraform plan
   ↓
Approval
   ↓
terraform apply
```

**Q29. How do you authenticate GitHub Actions with AWS?**

Two common approaches:

- AWS access keys stored in GitHub Secrets.
- AWS OIDC federation using an IAM role.

OIDC is generally preferred because it avoids long-lived AWS access keys.

**Q30. How do you prevent automatic Terraform Apply on every push?**

Use a separate manual deployment workflow or a protected GitHub Environment with approval.

**Q31. How do you manage Terraform state?**

Use a remote backend such as Amazon S3 with state locking enabled.

## **8. Advanced interview questions**

**Q32. What is a self-hosted runner?**

A self-hosted runner is a machine managed by your organization that executes GitHub Actions jobs.

**Q33. What is a matrix strategy?**

It runs the same job with multiple configurations.

```
strategy:
  matrix:
    node-version: [20, 22]
```

**Q34. How do you handle failed workflows?**

- Inspect failed job logs.
- Identify the first failing step.
- Check secrets and permissions.
- Verify dependencies and configuration.
- Correct and rerun.

**Q35. What is concurrency in GitHub Actions?**

It controls simultaneous workflow or job execution using concurrency groups.

**Q36. What is reusable workflow?**

A workflow that can be called by another workflow using `workflow_call`.

**Q37. What is the difference between reusable workflows and composite actions?**

- Reusable workflow: shares complete jobs or workflows.
- Composite action: packages multiple steps into one reusable action.

**Q38. How do you improve GitHub Actions security?**

- Use least-privilege permissions.
- Pin third-party actions to full commit SHAs.
- Use OIDC for cloud authentication.
- Protect production environments.
- Avoid printing secrets.
- Review third-party actions.

## **9. Practical interview scenarios**

| Scenario                            | Expected solution                                      |
| ----------------------------------- | ------------------------------------------------------ |
| Build succeeds but deployment fails | Inspect deployment job logs and credentials            |
| Workflow runs twice                 | Check push and pull request triggers                   |
| Docker push denied                  | Verify registry credentials and repository permissions |
| Terraform state lock error          | Check active operations before unlocking               |
| Artifact not found                  | Check artifact name, path and job dependency           |
| Deployment runs before build        | Configure `needs`                                      |
| Secret is empty                     | Check secret name, scope and environment               |
| Workflow takes too long             | Use dependency caching and parallel jobs               |

## **10. Interview practice – Answer one question at a time**

Let's practice like a real DevOps interview. I'll evaluate your answer, explain corrections and give the next question.


My recommendation: Prepare these 38 questions, then practice real-world GitHub Actions CI/CD scenarios for AWS, Docker, Kubernetes and Terraform.

By Nasa


# **Difference between Jenkins and GitHub Actions**

Both Jenkins and GitHub Actions are CI/CD automation tools used to build, test and deploy applications. However, they differ in architecture, setup, maintenance and integration.

## **1. Jenkins vs GitHub Actions**

[Securing Your Jenkins CI/CD Pipeline: Best Practices for Safe Deployments  | 01](https://images.openai.com/static-rsc-4/Smr8lKaeFYANHHIIlT_nCgQnLcwf6XcgTN3ZSHlaLBnl3nj5CbqEMomoYyFt-5r2_CFznxXcikUKr0dK27TwrN9dU0O9Jq1R_1XCpnma17ScuSBACdbj_ZXjqSjGyg9ICfZBL-2DK6WGhk4VRbMmpjAlotTgDUlR_vZ9EVsSXT4?purpose=inline)

**Jenkins**

Self-managed automation server

[CI/CD Pipeline Comparison: GitHub Actions vs Jenkins vs GitLab CI/CD vs Bambo | by Vishal | Medium](https://images.openai.com/static-rsc-4/Z3VyGlOwZMhaJkUPz5ihRa-twY8AnV9V_pN5qLubWvY9e2ES4ocAtb9kjGwG2q8EKZKT6qkZxGXes16LvLg-IqqnzIoEXc-_uoz-YEBbHONzr6orhE4aIPOMgQXOGaQ1U-9HQzVq5OpXlObUtJzHTJ9J17agsXs3ya4ijnlSQTU?purpose=inline)

**GitHub Actions**

GitHub-integrated automation platform

| Feature       | Jenkins                                      | GitHub Actions                              |
| ------------- | -------------------------------------------- | ------------------------------------------- |
| Type          | Open-source automation server                | CI/CD platform integrated with GitHub       |
| Installation  | Usually self-hosted                          | GitHub-hosted or self-hosted runners        |
| Configuration | Jenkinsfile                                  | YAML workflow                               |
| Language      | Groovy-based pipeline                        | YAML + shell/PowerShell                     |
| Controller    | Jenkins controller                           | GitHub manages orchestration                |
| Agents        | Jenkins agents                               | GitHub Actions runners                      |
| Plugins       | Large plugin ecosystem                       | Marketplace actions                         |
| Maintenance   | You manage server and upgrades               | GitHub manages hosted service               |
| Scalability   | Configure agents and infrastructure          | Hosted runners or self-hosted runners       |
| Integration   | Many tools through plugins                   | Strong GitHub integration                   |
| Cost          | Software is free; infrastructure costs apply | Free usage quotas and paid usage options    |
| Security      | Manage credentials and server security       | Secrets, permissions, environments and OIDC |

## **2. Architecture difference**

**Jenkins architecture**

**Jenkins Controller**

Pipeline scheduling and management

**Agent 1**

Build

**Agent 2**

Deploy

Agents execute pipeline tasks

**GitHub Actions architecture**

**GitHub Repository**

Workflow YAML

**GitHub Actions orchestration**

**Runner 1**

Build

**Runner 2**

Deploy

## **3. Pipeline syntax difference**

**Jenkins – Jenkinsfile**

```
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building application'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }
}
```

**GitHub Actions – workflow\.yml**

```
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v5

      - name: Build
        run: echo "Building application"

      - name: Test
        run: echo "Running tests"

      - name: Deploy
        run: echo "Deploying application"
```

## **4. Advantages and disadvantages**

| Jenkins                                  | GitHub Actions                                    |
| ---------------------------------------- | ------------------------------------------------- |
| Highly customizable                      | Easy GitHub integration                           |
| Extensive plugin ecosystem               | Easy YAML configuration                           |
| Full infrastructure control              | Less maintenance with hosted runners              |
| Works with many source control platforms | Best experience with GitHub repositories          |
| Requires server maintenance              | Hosted runner availability and usage limits apply |

## **5. Real-world DevOps example**

Suppose you have an application deployed on AWS EKS.

Both tools can implement this pipeline:

1

Developer pushes code to GitHub

2

Build application using Maven

3

Run unit tests

4

Perform SonarQube analysis

5

Build Docker image

6

Push image to Amazon ECR

7

Deploy to AWS EKS using Helm

The pipeline logic can be implemented in either Jenkins or GitHub Actions.

## **6. Which should you learn?**

For your DevOps career, I recommend knowing both:

- **Jenkins:** Learn controllers, agents, plugins, credentials, shared libraries, declarative pipelines and scripted pipelines.
- **GitHub Actions:** Learn workflows, events, jobs, runners, artifacts, secrets, reusable workflows, environments and Terraform integration.

**Interview answer:**

"Jenkins is an open-source, self-hosted automation server that provides extensive customization through plugins and pipeline scripts. GitHub Actions is a CI/CD automation platform integrated into GitHub that uses YAML workflows and GitHub-hosted or self-hosted runners. Jenkins offers greater infrastructure control, while GitHub Actions offers simpler GitHub-native automation with less maintenance when using hosted runners."
