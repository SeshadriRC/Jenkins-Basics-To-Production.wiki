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

