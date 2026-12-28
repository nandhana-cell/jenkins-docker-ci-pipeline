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
                sh 'exit 1'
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

    post {
        failure {
            mail to: 'nandhanagolden@gmail.com',
                 subject: "Jenkins Build Failed: ${env.JOB_NAME}",
                 body: """Hello,

Jenkins pipeline execution has failed.

Job: ${env.JOB_NAME}
Build Number: ${env.BUILD_NUMBER}
Build URL: ${env.BUILD_URL}

Please check the Jenkins Console Output.

Regards,
Jenkins"""
        }

        success {
            echo 'Jenkins pipeline completed successfully!'
        }
    }
}
