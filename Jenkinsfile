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
                    def rawBranch = (env.BRANCH_NAME ?: env.GIT_BRANCH ?: 'dev')
                        .replaceAll('^origin/', '')
                        .trim()
                        .toLowerCase()

                    def targetEnv = rawBranch.contains('prod') ? 'prod' :
                                    rawBranch.contains('stg')  ? 'stg'  :
                                    rawBranch.contains('dev')  ? 'dev'  :
                                    rawBranch.replaceAll('[^a-z0-9._-]', '-')

                    def hostPort = (targetEnv == 'prod') ? '5000' :
                                   (targetEnv == 'stg')  ? '5002' :
                                   (targetEnv == 'dev')  ? '5001' : '5099'

                    env.TARGET_ENV = targetEnv
                    env.HOST_PORT = hostPort
                    env.DOCKER_REPO_NAME = "${APP_NAME}-${targetEnv}"
                    env.LOCAL_IMAGE = "${APP_NAME}-${targetEnv}:${BUILD_NUMBER}"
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
