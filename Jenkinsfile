
pipeline {
    agent any

    environment {
        DOCKER_USER = 'YOUR_DOCKERHUB_USERNAME'
        IMAGE_NAME = 'jenkins-k8s-demo'
        DOCKER_CREDENTIALS = 'dockerhub-credentials'
    }

    stages {

        stage('Check Docker Installation') {
            steps {
                echo 'Checking Docker installation...'
                bat 'where docker'
                bat 'docker --version'
                bat 'docker ps'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                bat 'docker build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Logging in and pushing image...'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        @echo off
                        echo %DOCKER_PASSWORD% | docker login -u %DOCKER_USERNAME% --password-stdin
                        if errorlevel 1 exit /b 1

                        docker push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                        if errorlevel 1 exit /b 1

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo 'Deploying application to Minikube...'

                bat 'kubectl version --client'
                bat 'kubectl apply -f k8s/deployment.yaml'
                bat 'kubectl apply -f k8s/service.yaml'
                bat 'kubectl rollout status deployment/jenkins-k8s-demo --timeout=120s'
                bat 'kubectl get pods'
                bat 'kubectl get services'
            }
        }
    }

    post {
        always {
            echo 'Jenkins pipeline execution completed.'
        }

        success {
            echo 'Build and deployment successful!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}

