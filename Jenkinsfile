
pipeline {
    agent any

    environment {
        DOCKERHUB_REPO = 'learningdevelop/jenkins-cicd-web'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out GitHub repository'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'

                sh '''
                    docker build \
                      -t ${DOCKERHUB_REPO}:latest \
                      -t ${DOCKERHUB_REPO}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        trap 'docker logout || true' EXIT

                        echo "$DOCKERHUB_TOKEN" | \
                        docker login \
                          -u "$DOCKERHUB_USERNAME" \
                          --password-stdin
                        
                        docker push ${DOCKERHUB_REPO}:latest
                        docker push ${DOCKERHUB_REPO}:${BUILD_NUMBER}
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                echo 'Deploying Nginx container'

                sh '''
                    docker rm -f jenkins-cicd-web || true

                    docker run -d \
                      --name jenkins-cicd-web \
                      --restart unless-stopped \
                      -p 8084:80 \
                      ${DOCKERHUB_REPO}:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps --filter name=jenkins-cicd-web'
                echo 'Docker deployment completed'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}
