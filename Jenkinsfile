pipeline {
    agent any

    environment {
        IMAGE_NAME = "my-node-app"
        IMAGE_TAG = "latest"
        REGISTRY = "docker.io/<your-dockerhub-username>"
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/your/repo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $REGISTRY/$IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'docker login -u <your-user> -p <your-password>'
                sh 'docker push $REGISTRY/$IMAGE_NAME:$IMAGE_TAG'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s-deploy.yaml'
            }
        }
    }
}