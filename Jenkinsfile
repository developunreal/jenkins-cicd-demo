
pipeline {
    agent any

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
                sh 'docker build -t jenkins-cicd-web:latest .'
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
                      jenkins-cicd-web:latest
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
