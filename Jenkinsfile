pipeline {
    agent any

    environment {
        IMAGE_VERSION = "uat-${BUILD_NUMBER}"
        IMAGE_NAME = "ghcr.io/YOUR_GITHUB_USERNAME/jenkins-docker-practice:${IMAGE_VERSION}"
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME% .'
            }
        }

        stage('Push Docker Image') {
            steps {
                bat 'docker push %IMAGE_NAME%'
            }
        }
    }
}
