pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/bharanisri241-glitch/student-management-website.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t student-website .'
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                    docker stop student-website || true
                    docker rm student-website || true

                    docker run -d \
                      --name student-website \
                      --restart unless-stopped \
                      -p 80:80 \
                      student-website
                '''
            }
        }
    }
}
