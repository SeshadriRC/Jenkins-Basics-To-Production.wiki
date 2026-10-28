# Jenkins Sample Pipeline for DevOps Interview

## 1. Pipeline Overview

This pipeline automates the CI/CD process for an application.

```text
Developer pushes code to Git
          ↓
Jenkins Pipeline starts
          ↓
Checkout source code
          ↓
Build application using Maven
          ↓
Run unit tests
          ↓
Build Docker image
          ↓
Push image to Docker Hub
          ↓
Deploy application
```

## 2. Sample Jenkinsfile

```groovy
pipeline {
    agent any

    environment {
        APP_NAME = 'employee-app'
        DOCKER_IMAGE = 'your-dockerhub-username/employee-app'
        DOCKER_CREDENTIALS = 'dockerhub-creds'
    }

    options {
        timestamps()
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/your-username/employee-app.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKER_CREDENTIALS}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application to the target environment'
                // Add deployment commands here.
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
```

**Note:** Replace the Git repository URL and Docker Hub username with your actual values. Configure the `dockerhub-creds` credential in Jenkins. The Jenkins agent must have Maven, Docker, and the required permissions installed. The deployment stage is a placeholder; add the commands appropriate for your target environment.

The example separates packaging from testing for demonstration. In a real pipeline, prefer running tests as part of the build before publishing the artifact or image.

## 3. Important Jenkins Pipeline Concepts

| Keyword | Purpose |
|---|---|
| `pipeline` | Defines a Declarative Pipeline |
| `agent any` | Runs on any available eligible agent |
| `environment` | Defines environment variables |
| `stages` | Groups the pipeline stages |
| `stage` | Defines an individual stage |
| `steps` | Contains the commands or actions |
| `sh` | Executes shell commands on Unix/Linux agents |
| `withCredentials` | Makes stored credentials available securely within a block |
| `post` | Executes actions after pipeline completion |
| `timeout` | Stops a pipeline that exceeds the configured duration |
| `buildDiscarder` | Retains a limited number of builds |

## 4. Common DevOps Interview Questions

**Q1. What happens if the build stage fails?**

The pipeline normally stops executing subsequent stages. The `post { failure { ... } }` block runs to report the failure.

**Q2. How do you store passwords securely in Jenkins?**

Store them in **Jenkins Credentials** and access them using `withCredentials`. Never hardcode passwords in the Jenkinsfile.

**Q3. What is the difference between Declarative and Scripted Pipeline?**

- **Declarative:** Structured syntax with predefined sections such as `pipeline`, `stages`, and `steps`.
- **Scripted:** More flexible Groovy-based syntax using a `node` block and imperative logic.

**Q4. How do you deploy only after a successful build and test?**

Place deployment in a later stage. Jenkins normally proceeds to that stage only if the earlier stages succeed.

**Q5. How do you implement rollback?**

Keep track of the previously deployed image or release version. If deployment or health checks fail, redeploy the known-good version using an explicit rollback procedure.

## 5. Interview Answer

> "I use a Jenkins Declarative Pipeline to automate CI/CD. First, Jenkins checks out source code from Git, builds the application using Maven, and runs unit tests. Then it builds a Docker image, pushes it to a container registry using Jenkins Credentials, and deploys the image to the target environment. I also configure timeouts, build retention, failure handling, and notifications. For production, I include approval gates, health checks, and rollback procedures."
