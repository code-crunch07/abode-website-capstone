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
                sh 'test -f deployment.yaml'
                sh 'test -f service.yaml'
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
                        echo "$DOCKER_PASSWORD" | docker login \
                          --username "$DOCKER_USERNAME" \
                          --password-stdin

                        docker push codecrunchweb/abode-webapp:latest
                    '''
                }
            }
        }

        stage('Production Release') {
            when {
                expression {
                    return new Date().format('d') == '25'
                }
            }

            agent { label 'docker' }

            steps {
                echo '25th of the month — production release allowed.'

                withKubeConfig([
                    credentialsId: 'kubeconfig-abode'
                ]) {
                    sh '''
                        kubectl apply -f deployment.yaml
                        kubectl apply -f service.yaml

                        kubectl rollout status deployment/abode-webapp \
                          --timeout=180s

                        kubectl get deployment abode-webapp
                        kubectl get pods -l app=abode-webapp
                        kubectl get service abode-webapp
                    '''
                }
            }
        }
    }
}