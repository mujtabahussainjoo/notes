# Continuous Delivery (CD) Pipeline: Security and Deployment Tasks

## Overview

A Continuous Delivery (CD) pipeline automates the steps required to validate an application and prepare or release it to an environment. The slide lists six tasks:

1. Security scanning
2. Vulnerability scanning
3. Secret scanning
4. Static Application Security Testing (SAST)
5. Dynamic Application Security Testing (DAST)
6. Deployment

The checks can be arranged differently depending on the project. In a real pipeline, fast checks usually run early, while tests that require a running application happen in a test or staging environment before production release.

---

## 1. Security Scanning

### What it is

Security scanning looks for security weaknesses across an application's code, configuration, infrastructure, and deployment environment. It is a broad activity; the exact checks depend on the tools and scope selected.

### Example: FastAPI on AWS ECS Fargate

A scan might flag:
- An ECS task role with more AWS permissions than the application needs.
- A security group that allows unnecessary inbound traffic.
- A database that is publicly accessible when it should be private.
- An insecure infrastructure-as-code configuration.

### Example tools

- **Checkov** — scans infrastructure-as-code configuration.
- **Trivy** — can scan container images, filesystems, and configuration.
- **AWS Security Hub** — centralizes security findings from supported AWS services and integrations.

### Why it matters

It helps identify insecure configurations and design choices before they become production problems.

---

## 2. Vulnerability Scanning

### What it is

Vulnerability scanning checks software components for known security vulnerabilities. Depending on the scanner, the target may include application dependencies, operating-system packages, libraries, and container images.

### Example

A Python project might pin dependencies in `requirements.txt`:

```text
fastapi==0.100.0
requests==2.25.0
```

A scanner checks the selected package versions against vulnerability databases. A finding may include:
- The affected package and version.
- A CVE identifier, when one exists.
- Severity, such as Critical, High, Medium, or Low.
- A suggested fixed version or mitigation.

The versions above are only illustrative; whether they currently have a particular vulnerability must be checked with a current scanner and advisory database.

### Example tools

- **Trivy** — scans container images and filesystems for known vulnerabilities.
- **Snyk** — scans dependencies and container images.
- **Dependabot** — identifies vulnerable dependencies and can propose updates.
- **OWASP Dependency-Check** — checks dependencies against known vulnerability data.

### Why it matters

It reduces the risk of shipping components with known, unpatched vulnerabilities.

---

## 3. Secret Scanning

### What it is

Secret scanning detects credentials or sensitive tokens that have been accidentally exposed in source code, configuration files, commits, or other scanned locations.

Examples of secrets:
- AWS access keys and secret keys.
- Database passwords.
- OpenAI or other API keys.
- JWT signing secrets.
- Private keys and access tokens.

### Example

A developer accidentally commits credentials:

```python
OPENAI_API_KEY = "replace-with-a-secret"
AWS_SECRET_ACCESS_KEY = "replace-with-a-secret"
```

A secret scanner can flag the suspicious values and, when configured, block a commit or pull request.

### Example tools

- **GitHub Secret Scanning** — detects supported secret patterns in repositories.
- **Gitleaks** — scans repositories and history for secrets.
- **TruffleHog** — searches for secrets and can validate some findings.

### Why it matters

Exposed credentials can allow unauthorized access to cloud resources, data, or third-party services.

**Important response to exposure:** Revoke or rotate the exposed credential. Removing it from the latest source file is not enough if it was already committed or otherwise exposed. Review access logs and follow the incident-response process.

---

## 4. Static Application Security Testing (SAST)

### What it is

SAST analyzes application source code or related artifacts for security weaknesses without running the application. It is often called white-box testing because the analyzer examines the implementation.

### Example: potentially unsafe SQL construction

```python
query = "SELECT * FROM users WHERE id = " + user_id
```

If untrusted input is concatenated into SQL, this can create a SQL injection risk. A SAST tool may flag the unsafe data flow or query construction.

Prefer parameterized queries, for example:

```python
cursor.execute(
    "SELECT * FROM users WHERE id = %s",
    (user_id,)
)
```

The exact parameter placeholder syntax depends on the database driver.

### Other issues SAST may detect

- Hardcoded credentials.
- Unsafe input handling.
- Potential SQL injection paths.
- Insecure cryptographic usage.
- Use of dangerous functions or APIs.

### Example tools

- **Bandit** — Python-focused static security checks.
- **Semgrep** — static analysis using configurable rules.
- **SonarQube** — code quality and security analysis.
- **Checkmarx** — application security testing.

### Why it matters

It can find issues early, while developers are writing or reviewing code, before deployment.

**Remember:** SAST = analyze code without executing the application.

---

## 5. Dynamic Application Security Testing (DAST)

### What it is

DAST tests an application while it is running. It sends requests to the live test target and inspects responses for security weaknesses. It generally does not need access to the source code, so it is often called black-box testing.

### Example: running FastAPI service

Suppose a FastAPI service is deployed to a controlled staging environment:

```text
https://staging-api.example.com
```

A DAST tool can crawl or test the reachable endpoints and look for issues such as:
- Injection vulnerabilities exposed through HTTP requests.
- Authentication or authorization weaknesses.
- Cross-site scripting (where applicable).
- Insecure HTTP headers or configurations.
- Unexpectedly exposed endpoints.

The test target should be an environment you own or are explicitly authorized to test. Configure authentication and scope carefully to avoid destructive actions or unintended load.

### Example tools

- **OWASP ZAP** — web application security scanner and testing proxy.
- **Burp Suite** — web security testing platform.
- **Invicti** — dynamic application security testing.

### Why it matters

Some weaknesses are visible only when the application is running and interacting with its environment.

**Remember:** DAST = test the running application.

---

## 6. Deployment

### What it is

Deployment releases a validated application version to an environment, such as development, staging, or production.

### Example: deploying FastAPI to AWS ECS Fargate

A typical container deployment flow is:

1. **Build the Docker image** from the application and its Dockerfile.
2. **Tag the image** with a unique version, such as a Git commit SHA.
3. **Push the image to Amazon ECR** (Elastic Container Registry).
4. **Register a new ECS task-definition revision** that references the ECR image and required runtime settings.
5. **Update the ECS service** to use the new task-definition revision.
6. **Wait for the service deployment and health checks** to complete.
7. **Verify the application** using logs, metrics, health endpoints, and smoke tests.
8. **Roll back** to a known-good task-definition revision or image if the release fails, following the service's deployment strategy.

In a mature pipeline, these steps are automated with CI/CD tooling. The developer does not normally need to manually upload a Dockerfile to ECS: the build system builds the image, pushes it to ECR, and the deployment step points the ECS task definition to that image.

### Why it matters

Deployment makes the tested application version available in the target environment in a repeatable and traceable way.

---

## 7. How the six tasks fit together

A simplified pipeline based on the slide:

```text
Code change / Pull request
        |
        v
Security scanning
        |
        v
Vulnerability scanning
        |
        v
Secret scanning
        |
        v
SAST
        |
        v
Build and publish application image
        |
        v
Deploy to test / staging environment
        |
        v
DAST against the running application
        |
        v
Approval / release policy
        |
        v
Deploy to production
        |
        v
Health checks and monitoring
```

This is an example sequence, not a universal mandatory order. For instance, container vulnerability scanning can run after the image is built, and secret scanning may run both on commits and in the repository's history. DAST generally needs a running target, so it is commonly run against a test or staging deployment before production release.

A pipeline should define what happens when a check fails. Typical policies block release for confirmed critical findings, while lower-severity findings may require a ticket, an exception, or remediation within a defined period.

---

## 8. Quick comparison for interviews

| Task | Main target | Does the app need to be running? |
|---|---|---|
| Security scanning | Broad security posture and configuration | Not necessarily |
| Vulnerability scanning | Dependencies, OS packages, libraries, container images | No, in common scanning workflows |
| Secret scanning | Credentials and tokens in code or repository content | No |
| SAST | Source code and code-level data flows | No |
| DAST | Reachable behavior of a running application | Yes |
| Deployment | Release of the built application to an environment | The target environment receives the application |

### Key distinctions

- **Security scanning vs. vulnerability scanning:** Security scanning is the broader umbrella. Vulnerability scanning focuses on known weaknesses in components or systems.
- **Vulnerability scanning vs. secret scanning:** Vulnerability scanning looks for known flaws in software components; secret scanning looks for exposed credentials.
- **SAST vs. DAST:** SAST analyzes code without running it; DAST tests a running application from the outside.
- **DAST vs. deployment:** DAST is a security test. Deployment is the release process. DAST is often run after deploying to staging and before production release.

---

## 9. Interview-ready answer

**Question: What are the security-related tasks in a Continuous Delivery pipeline?**

A good answer:

"A CD pipeline can include broad security scanning, dependency and container vulnerability scanning, secret scanning, SAST, and DAST. Security and vulnerability scans identify configuration weaknesses and known vulnerable components. Secret scanning detects credentials accidentally committed to the repository. SAST analyzes source code without executing the application, while DAST tests the running application through its exposed interfaces. After the required checks pass, the pipeline deploys the validated build to the target environment. In a production pipeline, I would run DAST against staging before production release and enforce policies for handling critical findings."

---

## 10. Quick revision questions

1. What is the difference between SAST and DAST?
2. Which check detects an accidentally committed API key?
3. Which scan checks Python packages and Docker base-image packages for known CVEs?
4. Does DAST require a running application?
5. What AWS service stores Docker images for ECS deployments?
6. In an ECS Fargate deployment, what does the ECS task definition reference?
7. Why should exposed credentials be rotated instead of merely deleted from source code?

## 11. One-line memory aid

- **Security scanning:** Is the overall system configured securely?
- **Vulnerability scanning:** Do components contain known vulnerabilities?
- **Secret scanning:** Have credentials been exposed?
- **SAST:** Is there a security weakness in the code?
- **DAST:** Does the running application expose a security weakness?
- **Deployment:** Can we release the validated application safely?
