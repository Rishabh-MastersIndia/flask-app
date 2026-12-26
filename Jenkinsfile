pipeline {
    agent any
    environment {
        MK = 'sudo -u rishabhgarg /usr/local/bin/minikube'
    }
    stages {
        stage('Build') {
            steps {
                sh 'docker build -t flask-app:$BUILD_NUMBER .'
            }
        }
        stage('Load') {
            steps {
                sh '$MK image load flask-app:$BUILD_NUMBER'
            }
        }
        stage('Deploy') {
            steps {
                sh '$MK kubectl -- set image deployment/flask-app flask-app=flask-app:$BUILD_NUMBER'
                sh '$MK kubectl -- rollout status deployment/flask-app --timeout=120s'
            }
        }
    }
}
