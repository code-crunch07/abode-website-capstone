pipeline {
    agent none

    stages {

        stage('Checkout') {
            agent { label 'docker' }
            steps {
                checkout scm
            }
        }

        stage('Test') {
            agent { label 'docker' }
            steps {
                sh 'test -f index.html'
                echo 'Application test passed.'
            }
        }

        stage('Docker Build') {
            agent { label 'docker' }
            steps {
                sh '''
                    docker build \
                      --platform linux/amd64 \
                      -t codecrunchweb/abode-webapp:latest .
                '''
            }
        }
    }
}
