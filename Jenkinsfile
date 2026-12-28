pipeline {
    agent any

    environment {
        DOCKER_USER = 'anagha94'
        IMAGE_NAME = 'jenkins-k8s-demo'
    }

    stages {

        stage('Build Docker Image') {
            steps {
                sh '''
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
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USERNAME" --password-stdin

                        docker push $DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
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
            sh 'docker logout || true'
        }
    }
}
