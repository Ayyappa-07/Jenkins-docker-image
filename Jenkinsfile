pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checked out'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-docker-demo:1.0 .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker run --rm jenkins-docker-demo:1.0'
            }
        }
    }
}
