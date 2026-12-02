
pipeline {
    agent any

    tools {
        nodejs 'NodeJS-22'
    }

    environment {
        IMAGE_NAME = 'enrita09docker/cicd-kubernetes-lab7'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install and Test') {
            steps {
                sh 'npm install'
                sh 'npm test'
            }
        }

        stage('Build and Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        export PATH="/opt/docker:$PATH"

                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

                        docker build -t $IMAGE_NAME:$BUILD_NUMBER -t $IMAGE_NAME:latest .

                        docker push $IMAGE_NAME:$BUILD_NUMBER
                        docker push $IMAGE_NAME:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    export PATH="/opt/kubectl:$PATH"

                    kubectl set image deployment/cicd-app \
                    cicd-app=$IMAGE_NAME:$BUILD_NUMBER -n default

                    kubectl rollout status deployment/cicd-app -n default
                '''
            }
        }
    }
}
