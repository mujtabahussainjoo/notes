# Jenkinsfile: Simple Explanation of a CI Pipeline

## What is a Jenkinsfile?

A **Jenkinsfile** is a text file that defines the steps Jenkins should run to build, check, and test a project automatically.

It is usually stored in the project's Git repository. Jenkins reads it and runs the pipeline when the configured trigger occurs, such as a code push or pull request.

The screenshot shows a Declarative Pipeline with these stages:

1. Checkout
2. Setup
3. Linting
4. Unit Testing

---

## The example from the lesson

The visible code in the screenshot is:

```groovy
pipeline {
    agent {
        dockerfile {
            filename 'Dockerfile.build'
        }
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup') {
            steps {
                script {
                    sh "pip install -r requirements.txt"
                }
            }
        }

        stage('Linting') {
            steps {
                script {
                    sh "pylint **/*.py"
                }
            }
        }

        stage('Unit Testing') {
            steps {
                script {
                    sh "python -m unittest discover -s tests/unit"
                }
            }
        }
    }
}
```

*Note: The screenshot cuts off the bottom of the Unit Testing stage. The test command above is the command visible in the screenshot.*

---

## Understand it point by point

### 1. `pipeline { }`

This is the starting point of a Declarative Jenkins Pipeline.

It tells Jenkins that the instructions inside this block define the pipeline.

### 2. `agent { dockerfile { filename 'Dockerfile.build' } }`

This tells Jenkins to use a Docker environment created from the file named `Dockerfile.build`.

In simple words:
- Jenkins finds `Dockerfile.build` in the checked-out project workspace.
- Jenkins builds/uses a Docker image from that Dockerfile for the pipeline agent.
- Pipeline commands run inside that Docker-based environment.

The Dockerfile should provide the tools required by the pipeline, such as Python and pip.

### 3. `stages { }`

This block contains the major stages of the pipeline.

Each stage represents one logical part of the CI process.

### 4. Checkout stage

```groovy
stage('Checkout') {
    steps {
        checkout scm
    }
}
```

**Meaning:** Get the project's source code from the configured source-control repository.

- `stage('Checkout')` gives this stage its name.
- `steps` contains the commands Jenkins executes.
- `checkout scm` checks out the source code using the repository and revision configured for the Jenkins job.

**Simple example:** A developer pushes Python code to Git. Jenkins checks out that version so it can run the following steps.

### 5. Setup stage

```groovy
stage('Setup') {
    steps {
        script {
            sh "pip install -r requirements.txt"
        }
    }
}
```

**Meaning:** Install the Python packages needed by the project.

- `script { }` allows scripted Pipeline statements inside this Declarative Pipeline.
- `sh` runs a shell command on the Jenkins agent.
- `pip install -r requirements.txt` installs the dependencies listed in the file.

**Example:** If `requirements.txt` contains FastAPI, Uvicorn, and pytest, pip installs those packages into the environment used by the build.

### 6. Linting stage

```groovy
stage('Linting') {
    steps {
        script {
            sh "pylint **/*.py"
        }
    }
}
```

**Meaning:** Check Python source files for coding issues and style problems using Pylint.

It can report issues such as:
- Unused imports or variables.
- Some undefined names.
- Poor coding practices.
- Style and convention violations.

**Why?** It helps maintain readable and consistent code.

A linting failure can mark the pipeline as failed, depending on how the command and Jenkins job are configured.

### 7. Unit Testing stage

```groovy
stage('Unit Testing') {
    steps {
        script {
            sh "python -m unittest discover -s tests/unit"
        }
    }
}
```

**Meaning:** Run the project's unit tests using Python's built-in `unittest` framework.

Breakdown:
- `python -m unittest` runs the unittest module.
- `discover` tells unittest to find test files automatically.
- `-s tests/unit` tells it to start searching in the `tests/unit` directory.

**Example:** Tests might check whether a function correctly calculates a total, validates input, or returns the expected result.

If a test fails, the command normally exits with a non-zero status, which causes the Jenkins step and pipeline to fail unless failure handling changes that behavior.

---

## Overall flow

```text
Developer pushes code to Git
          |
          v
     Jenkins starts
          |
          v
  Docker build environment
   (Dockerfile.build)
          |
          v
       Checkout
    Get source code
          |
          v
         Setup
 Install requirements.txt
          |
          v
        Linting
  Run Pylint on Python files
          |
          v
     Unit Testing
 Run tests in tests/unit
          |
          v
  CI checks complete
```

The screenshot covers checkout, dependency installation, linting, and unit testing. It does **not** show a build, Docker image publishing, or deployment stage.

---

## Important Jenkins terms

| Term | Simple meaning |
|---|---|
| Jenkinsfile | File that defines the pipeline |
| `pipeline` | Declares the pipeline |
| `agent` | Where/how the pipeline runs |
| `dockerfile` | Uses a Dockerfile to provide the agent environment |
| `stages` | Groups the pipeline into major phases |
| `stage` | One phase, such as Checkout or Testing |
| `steps` | Actions Jenkins performs in a stage |
| `checkout scm` | Checks out the configured source code |
| `sh` | Runs a shell command |
| `requirements.txt` | Lists Python dependencies |
| Pylint | Checks Python code quality and common issues |
| unittest | Python's built-in unit-testing framework |

---

## Interview quick revision

**Q1. What is a Jenkinsfile?**  
A Jenkinsfile defines a Jenkins pipeline as code. It is commonly stored in the source repository.

**Q2. What does `checkout scm` do?**  
It checks out the source code and revision configured for the Jenkins job.

**Q3. Why use `agent { dockerfile { ... } }`?**  
It lets the pipeline run in a Docker-based environment defined by a Dockerfile, helping provide a consistent set of build tools.

**Q4. What does `pip install -r requirements.txt` do?**  
It installs the Python packages listed in requirements.txt.

**Q5. What is the purpose of Pylint?**  
It statically checks Python code for potential errors, code-quality issues, and style problems.

**Q6. What does the unittest command do?**  
It discovers and runs unit tests from the specified tests directory.

**Q7. Is this a complete Continuous Delivery pipeline?**  
No. The screenshot shows CI checks. It does not show packaging, publishing an artifact or container image, or deploying the application.

---

## Remember in one line

- **Checkout:** Get the code.
- **Setup:** Install dependencies.
- **Linting:** Check code quality.
- **Unit Testing:** Verify small units of code behave as expected.
