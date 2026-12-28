pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Starting Jenkins Docker CI Pipeline'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-docker-ci:latest .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d --name jenkins-ci-test -p 8081:80 jenkins-docker-ci:latest'
            }
        }

        stage('Test Application') {
            steps {
                sh 'sleep 3'
                sh 'curl -f http://localhost:8081'
                echo 'Application test successful!'
            }
        }

        stage('Cleanup') {
            steps {
                sh 'docker rm -f jenkins-ci-test'
            }
        }
    }
}
