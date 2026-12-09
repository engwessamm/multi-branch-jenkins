pipeline {
    agent any

    environment {
        APP_NAME = 'new-app'
        REPO_URL = 'https://github.com/MohamedMagdy840/jenkins-repo.git'
    }

    stages {
        stage('Getting Repo files') {
            steps {
                git branch: "${GIT_BRANCH}", credentialsId: 'github', url: "${REPO_URL}"
            }
        }

        stage('Configure Environment') {
            steps {
                script {
                    def branchName = (env.BRANCH_NAME ?: env.GIT_BRANCH ?: 'dev')
                        .replaceAll('^origin/', '')
                        .trim()
                        .toLowerCase()

                    if (branchName.contains('prod')) {
                        env.TARGET_ENV = 'prod'
                        env.HOST_PORT  = '5000'
                    } else if (branchName.contains('stg')) {
                        env.TARGET_ENV = 'stg'
                        env.HOST_PORT  = '5002'
                    } else {
                        env.TARGET_ENV = 'dev'
                        env.HOST_PORT  = '5001'
                    }

                    env.DOCKER_REPO_NAME = "${APP_NAME}-${env.TARGET_ENV}"
                    env.LOCAL_IMAGE      = "${APP_NAME}-${env.TARGET_ENV}:${BUILD_NUMBER}"
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh '''
                        set -eu
                        docker build -t "$LOCAL_IMAGE" .
                    '''
                }
            }
        }

        stage('Push Docker Image') {
            when {
                anyOf {
                    environment name: 'TARGET_ENV', value: 'dev'
                    environment name: 'TARGET_ENV', value: 'stg'
                    environment name: 'TARGET_ENV', value: 'prod'
                }
            }
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'docker', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                        sh '''
                            set -eu
                            REMOTE_IMAGE="${DOCKER_USERNAME}/${DOCKER_REPO_NAME}:${BUILD_NUMBER}"
                            echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
                            docker tag "$LOCAL_IMAGE" "$REMOTE_IMAGE"
                            docker push "$REMOTE_IMAGE"
                        '''
                    }
                }
            }
        }

        stage('Approve Prod Deployment') {
            when {
                environment name: 'TARGET_ENV', value: 'prod'
            }
            steps {
                input message: "Approve running ${APP_NAME} on PROD (port ${HOST_PORT})?", ok: 'Proceed'
            }
        }

        stage('Run Docker Container') {
            steps {
                script {
                    sh '''
                        set -eu
                        CONTAINER_NAME="${DOCKER_REPO_NAME}-${BUILD_NUMBER}"
                        docker rm -f "$CONTAINER_NAME" 2>/dev/null || true
                        docker run -d -p "${HOST_PORT}:5000" --name "$CONTAINER_NAME" "$LOCAL_IMAGE"
                    '''
                }
            }
        }
    }
}
