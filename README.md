# Simple Jenkins Multibranch Pipeline

## Project Overview

This project demonstrates how to implement a **Jenkins Multibranch Pipeline** using a simple shell-based application.

Jenkins automatically detects Git branches and executes the pipeline based on the branch name, using a branch-specific environment configuration for each one. It is designed for beginners learning core Jenkins Multibranch Pipeline concepts.

## Project Structure

```text
simple-multibranch-app/
├── Jenkinsfile
├── app.sh
├── README.md
└── config/
    ├── dev.properties
    ├── qa.properties
    ├── staging.properties
    └── prod.properties
```

## Git Branches and Environments

| Git Branch | Environment | Server Port |
| :--- | :--- | :--- |
| `dev` | `DEV` | `8081` |
| `qa` | `QA` | `8082` |
| `staging` | `STAGING` | `8083` |
| `main` | `PROD` | `8084` |

## Application Details

The application (`app.sh`) is a Bash script that prints:

- Application name
- Git branch name
- Deployment environment
- Execution status

## Jenkins Pipeline Stages

The `Jenkinsfile` runs through the following stages:

1. **Initialize** — Identifies the Git branch and selects the matching configuration file.
2. **Checkout Validation** — Checks whether required project files exist.
3. **Load Environment** — Loads environment-specific properties.
4. **Build** — Creates a simple build artifact.
5. **Test** — Validates the generated build artifact.
6. **Run Application** — Executes the Bash application script.

## Environment Configuration

Each environment uses its own properties file under `config/`.

Example (`config/dev.properties`):

```properties
ENVIRONMENT=DEV
SERVER_PORT=8081
```

Example (`config/qa.properties`):

```properties
ENVIRONMENT=QA
SERVER_PORT=8082
```

## Jenkins Multibranch Pipeline Setup

1. Open the **Jenkins Dashboard**.
2. Click **New Item**.
3. Enter the job name: `simple-multibranch-app`.
4. Select **Multibranch Pipeline** and click **OK**.
5. Under **Branch Sources**, select **Git**.
6. Enter your GitHub repository URL.
7. Configure branch discovery as needed.
8. Save the configuration.
9. Click **Scan Multibranch Pipeline Now**.

Jenkins automatically discovers the branches and creates individual jobs for each one.

## Expected Pipeline Output

Example output for the `dev` branch:

```text
Branch: dev
Selected Config: config/dev.properties

Environment: DEV
Server Port: 8081

Building application...
Application build successful

Application test passed

Application : Simple Demo App
Git Branch  : dev
Environment : DEV

Application executed successfully!

BUILD SUCCESSFUL: dev
```

## Technologies Used

- Git and GitHub
- Jenkins
- Jenkins Declarative Pipeline
- Linux Shell Scripting / Bash

## Learning Objectives

After completing this project, you will understand:

- Jenkins Multibranch Pipeline workflows
- Automatic Git branch discovery
- Branch-based environment selection
- Environment-specific configuration management
- Jenkins Declarative Pipeline stages
- Basic build and test automation
- Running shell scripts from Jenkins