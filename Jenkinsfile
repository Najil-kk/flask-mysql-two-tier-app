// Employee Management System - Jenkins Declarative Pipeline
//
// Jenkins credentials required (Manage Jenkins > Credentials > Global):
//   dockerhub-creds : "Username with password"  (Docker Hub username + Docker Hub access token)
//   ec2-ssh-key     : "SSH Username with private key"  (username: ubuntu, private key: your EC2 .pem)
//   ec2-host        : "Secret text"                    (EC2 public IP or DNS name)
//   ems-env-file    : "Secret file"                    (your production .env file - see README)
// No password, key or secret is stored in this repository.

pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
    }

    // Starts the pipeline on every push when the GitHub webhook is configured.
    triggers {
        githubPush()
    }

    environment {
        IMAGE_NAME            = 'najil123/flask-mysql-notes'
        DOCKER_CREDENTIALS_ID = 'dockerhub-creds'
        IMAGE_TAG             = "${env.BUILD_NUMBER}"
        BUNDLE_DIR            = 'deploy-bundle'
        REMOTE_DIR            = 'employee-management'
    }

    stages {
        stage('Checkout Source Code') {
            steps {
                checkout scm
                sh 'git log -1 --pretty="Commit: %h - %s (%an)"'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Run Python Tests') {
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail
                    . .venv/bin/activate
                    python -m pytest tests -v --junitxml=test-results.xml
                '''
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'test-results.xml'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail
                    docker build -t "${IMAGE_NAME}:${IMAGE_TAG}" -t "${IMAGE_NAME}:latest" .
                    docker image ls "${IMAGE_NAME}"
                '''
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: env.DOCKER_CREDENTIALS_ID,
                                                  usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh '''#!/bin/bash
                        set -euo pipefail
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push "${IMAGE_NAME}:${IMAGE_TAG}"
                        docker push "${IMAGE_NAME}:latest"
                        docker logout
                    '''
                }
            }
        }

        stage('Prepare Deployment Files') {
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail
                    rm -rf "${BUNDLE_DIR}"
                    mkdir -p "${BUNDLE_DIR}/nginx"
                    cp docker-compose.yml "${BUNDLE_DIR}/docker-compose.yml"
                    cp nginx/default.conf "${BUNDLE_DIR}/nginx/default.conf"
                    ls -lh "${BUNDLE_DIR}"
                '''
            }
        }

        stage('Deploy to AWS EC2') {
            steps {
                withCredentials([
                    sshUserPrivateKey(credentialsId: 'ec2-ssh-key', keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER'),
                    string(credentialsId: 'ec2-host', variable: 'EC2_HOST'),
                    file(credentialsId: 'ems-env-file', variable: 'ENV_FILE'),
                    usernamePassword(credentialsId: env.DOCKER_CREDENTIALS_ID, usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')
                ]) {
                    sh '''#!/bin/bash
                        set -euo pipefail
                        SSH_OPTS=(-i "$SSH_KEY" -o StrictHostKeyChecking=accept-new -o UserKnownHostsFile="$WORKSPACE/.known_hosts" -o ServerAliveInterval=30)
                        REMOTE="$SSH_USER@$EC2_HOST"

                        ssh "${SSH_OPTS[@]}" "$REMOTE" "mkdir -p ~/${REMOTE_DIR}/nginx"
                        scp "${SSH_OPTS[@]}" "${BUNDLE_DIR}/docker-compose.yml" "$REMOTE:${REMOTE_DIR}/docker-compose.yml"
                        scp "${SSH_OPTS[@]}" "${BUNDLE_DIR}/nginx/default.conf" "$REMOTE:${REMOTE_DIR}/nginx/default.conf"
                        scp "${SSH_OPTS[@]}" "$ENV_FILE" "$REMOTE:${REMOTE_DIR}/.env.new"

                        # Docker Hub login on the server (password is sent through stdin, never printed)
                        printf '%s' "$DH_PASS" | ssh "${SSH_OPTS[@]}" "$REMOTE" "docker login -u '$DH_USER' --password-stdin"

                        ssh "${SSH_OPTS[@]}" "$REMOTE" "IMAGE_NAME=${IMAGE_NAME} IMAGE_TAG=${IMAGE_TAG} REMOTE_DIR=${REMOTE_DIR} bash -s" <<'REMOTE_SCRIPT'
set -euo pipefail
cd ~/"${REMOTE_DIR}"
# Keep the secrets from Jenkins, but pin the image name and tag to this build
grep -v -e '^APP_TAG=' -e '^IMAGE_NAME=' .env.new > .env || true
echo "IMAGE_NAME=${IMAGE_NAME}" >> .env
echo "APP_TAG=${IMAGE_TAG}" >> .env
rm -f .env.new
chmod 600 .env
docker compose pull web
docker compose up -d --remove-orphans
docker logout
docker image prune -f > /dev/null
REMOTE_SCRIPT
                    '''
                }
            }
        }

        stage('Verify Application Deployment') {
            steps {
                withCredentials([
                    sshUserPrivateKey(credentialsId: 'ec2-ssh-key', keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER'),
                    string(credentialsId: 'ec2-host', variable: 'EC2_HOST')
                ]) {
                    sh '''#!/bin/bash
                        set -euo pipefail
                        SSH_OPTS=(-i "$SSH_KEY" -o StrictHostKeyChecking=accept-new -o UserKnownHostsFile="$WORKSPACE/.known_hosts")
                        ssh "${SSH_OPTS[@]}" "$SSH_USER@$EC2_HOST" "cd ~/${REMOTE_DIR} && docker compose ps"
                        # /health also checks the database connection
                        curl -fsS --retry 12 --retry-delay 5 --retry-connrefused --max-time 10 "http://${EC2_HOST}/health"
                        echo
                        echo "Deployment verified - the application is live."
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Build #${env.BUILD_NUMBER} deployed successfully (${env.IMAGE_NAME}:${env.IMAGE_TAG})."
        }
        failure {
            echo "Build #${env.BUILD_NUMBER} failed - open the stage that is red and read its log."
        }
        always {
            sh 'rm -rf "${BUNDLE_DIR}" .venv .known_hosts || true'
            sh 'docker image prune -f > /dev/null || true'
        }
    }
}
