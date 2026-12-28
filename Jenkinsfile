pipeline {
    agent any

    environment {
        DOCKER_USER = 'anagha94'
        IMAGE_NAME = 'jenkins-k8s-demo'
    }
stage('Check Docker Installation') {
    steps {
        bat 'echo Checking Docker'
        bat 'where docker'
        bat '"C:\\Users\\hp\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" --version'
    }
}

    stages {

        stage('Build Docker Image') {
            steps {
                bat '''
                    docker build -t $DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USERNAME" --password-stdin

                        docker push $DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                bat '''
                    sed "s|IMAGE_PLACEHOLDER|$DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER|g" \
                    k8s/deployment.yaml | kubectl apply -f -

                    kubectl apply -f k8s/service.yaml

                    kubectl rollout status deployment/jenkins-demo \
                    --timeout=180s
                '''
            }
        }
    }

    post {
        always {
            bat 'docker logout || true'
        }
    }
}
