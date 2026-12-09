pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('GitHub Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/AryanSingh090/jenkins.git'
            }
        }

        stage('Docker Image Build') {
            steps {
                sh 'docker build -t webapp .'
            }
        }

        stage('Container Execution') {
            steps {
                sh 'docker rm -f webapp-container || true'
                sh 'docker run -d --name webapp-container -p 8081:80 webapp'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'curl --fail --retry 5 --retry-connrefused http://localhost:8081'
            }
        }
    }
}
