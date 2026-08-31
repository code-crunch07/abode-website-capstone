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
                echo 'Running application tests...'
                sh 'test -f index.html'
                sh 'test -f Dockerfile'
                echo 'Tests passed.'
            }
        }

        stage('Docker Build') {
            agent { label 'docker' }
            steps {
                echo 'Building Docker image...'
                sh '''
                    docker build \
                      --platform linux/amd64 \
                      -t codecrunchweb/abode-webapp:latest .
                '''
            }
        }

        stage('Docker Push') {
            agent { label 'docker' }
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-abode',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | \
                        docker login \
                        --username "$DOCKER_USERNAME" \
                        --password-stdin

                        docker push codecrunchweb/abode-webapp:latest
                    '''
                }
            }
        }
    }
}
