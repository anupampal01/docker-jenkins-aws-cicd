pipeline {
    agent any
    stages {
        stage('Pull Docker Images') {
            steps {
                sh 'docker pull your-dockerhub-user/fresher-backend:latest'
                sh 'docker pull your-dockerhub-user/fresher-frontend:latest'
            }
        }
        stage('Deploy Containers') {
            steps {
                sh 'docker stop backend || true && docker rm backend || true'
                sh 'docker stop frontend || true && docker rm frontend || true'
                sh 'docker run -d --name backend -p 5000:5000 your-dockerhub-user/fresher-backend:latest'
                sh 'docker run -d --name frontend -p 80:80 your-dockerhub-user/fresher-frontend:latest'
            }
        }
    }
}
