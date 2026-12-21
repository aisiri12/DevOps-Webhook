
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'python aisiri.py'
            }
        }

        stage('Test') {
            steps {
                bat 'echo "AISIRI executed successfully!"'
            }
        }
    }

    post {
        success {
            echo 'AISIRI Pipeline Successful!'
        }

        failure {
            echo 'AISIRI Pipeline Failed!'
        }
    }
}
