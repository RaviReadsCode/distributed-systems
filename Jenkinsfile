pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }
        stage('Maven Build') {
            steps {
                dir('projects/01-url-shortener') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean package -DskipTests'
                }
            }
        }
        stage('Docker Build') {
            steps {
                dir('projects/01-url-shortener') {
                    sh 'docker build --no-cache -t url-shortener:latest .'
                }
            }
        }
    }

    post {
        success {
            echo 'Maven build and Docker image creation completed successfully.'
        }
        failure {
            echo 'Build failed. Please check the logs for details.'
        }
    }
}
