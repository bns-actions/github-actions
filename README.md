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

**GitHub Actions quiz**

Question 1 of 5

**What is GitHub Actions?**

A. A cloud storage service

B. A CI/CD automation platform

C. A container orchestration tool

D. A source code editor

Check answer

My recommendation: Prepare these 38 questions, then practice real-world GitHub Actions CI/CD scenarios for AWS, Docker, Kubernetes and Terraform.
