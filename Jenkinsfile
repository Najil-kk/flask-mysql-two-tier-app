pipeline {
    agent any

    environment {
        IMAGE_NAME = 'najil123/flask-mysql-notes'
        DOCKER_CREDENTIALS_ID = 'dockerhub-creds'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKER_CREDENTIALS_ID}",
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                        docker push ${IMAGE_NAME}:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy with Docker Compose') {
            steps {
                sh '''
                    export DOCKERHUB_USERNAME="${IMAGE_NAME%%/*}"
                    docker compose down
                    docker compose pull app
                    docker compose up -d --no-build
                    docker compose ps
                '''
            }
        }

        stage('Verify Application') {
            steps {
                sh '''
                    for attempt in $(seq 1 20); do
                        if curl --fail --silent http://localhost:5000/health; then
                            echo "Application is healthy"
                            exit 0
                        fi
                        sleep 5
                    done
                    echo "Application health check failed"
                    docker compose logs app db
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            sh 'docker image prune -f || true'
        }
        success {
            echo 'Two-tier Notes application deployed successfully.'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs and Docker Compose logs.'
        }
    }
}
