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
        stage('Docker Application') {
            steps {
                sh '''
                    docker rm -f url-shortener-container || true

                    docker run -d \
                        --name url-shortener-container \
                        --restart unless-stopped \
                        -p 8080:8080 \
                        url-shortener:latest
                    
                    sleep 5

                    docker inspect --format='{{.State.Status}}' url-shortener-container
                '''
            }
        }
    }

    post {
        success {
            echo 'Application built and Deployed successfully.'
        }
        failure {
            echo 'Pipeline failed. Please check the logs for details.'
        }
    }
}
