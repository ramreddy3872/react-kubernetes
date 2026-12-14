
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out GitHub repository'
                checkout scm
            }
        }

        stage('Validate Kubernetes YAML') {
            steps {
                bat 'kubectl apply --dry-run=client -f k8s/'
            }
        }

        stage('Deploy Nginx') {
            steps {
                bat 'kubectl apply -f k8s/'
            }
        }

        stage('Verify Deployment') {
            steps {
                bat 'kubectl get pods'
                bat 'kubectl get deployments'
                bat 'kubectl get services'
            }
        }
    }
}
