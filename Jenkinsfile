
pipeline {
    agent any

    environment {
        DOCKER_USER = 'anagha94'
        IMAGE_NAME = 'jenkins-k8s-demo'
        DOCKER_CREDENTIALS = 'dockerhub-credentials'

        DOCKER_EXE = 'C:\\Users\\hp\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
        KUBECTL_EXE = 'C:\\Users\\hp\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\kubectl.exe'

        KUBECONFIG = 'C:\\ProgramData\\Jenkins\\.kube\\config'
    }

    stages {

        stage('Check Docker Installation') {
            steps {
                echo 'Checking Docker installation...'

                bat '"%DOCKER_EXE%" --version'
                bat '"%DOCKER_EXE%" ps'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'

                bat '"%DOCKER_EXE%" build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .'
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

                        echo Logging in to Docker Hub...

                        powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | & $env:DOCKER_EXE login --username $env:DOCKER_USERNAME --password-stdin; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }"

                        if errorlevel 1 exit /b 1

                        echo Pushing Docker image...

                        "%DOCKER_EXE%" push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%

                        if errorlevel 1 exit /b 1

                        echo Docker image pushed successfully.

                        "%DOCKER_EXE%" logout
                    '''
                }
            }
        }

        stage('Check Kubernetes Installation') {
            steps {
                echo 'Checking Kubernetes installation...'

                bat '"%KUBECTL_EXE%" version --client'
                bat '"%KUBECTL_EXE%" config current-context'
                bat '"%KUBECTL_EXE%" get nodes'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo 'Deploying application to Minikube...'

                bat '"%KUBECTL_EXE%" apply -f k8s/deployment.yaml'
                bat '"%KUBECTL_EXE%" apply -f k8s/service.yaml'

                bat '"%KUBECTL_EXE%" get pods'
                bat '"%KUBECTL_EXE%" get services'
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

