pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/omkarsakhare07/demo-cicd.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t demo-cicd .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh 'docker rm -f demo-website || true'
                sh 'docker run -d --name demo-website -p 3000:80 demo-cicd'
            }
        }
    }
}
