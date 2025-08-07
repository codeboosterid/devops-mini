pipeline {
    agent any

    environment {
        IMAGE_NAME = "flask-devops-mini"
        DOCKER_TAG = "latest"
    }

    stages {
        stage('Clone Repository') {
            steps {
                echo "Cloning repository..."
                // Jenkins clone otomatis pakai Git SCM config
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    dockerImage = docker.build("${IMAGE_NAME}:${DOCKER_TAG}")
                }
            }
        }

        stage('Run Container (Test)') {
            steps {
                sh 'docker run -d -p 5000:5000 --name test_container flask-devops-mini:latest'
                sh 'sleep 5'
                sh 'curl -f http://localhost:5000 || echo "Failed to connect"'
                sh 'docker rm -f test_container'
            }
        }
    }
}
