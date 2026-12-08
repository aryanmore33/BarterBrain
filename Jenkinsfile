pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '15'))
    }

    environment {
        DOCKERHUB_REPO = 'aryanmore33/barterbrain-backend'
        // IMAGE_TAG = ''
        // IMAGE_NAME = ''
    }

    stages {
        stage("Checkout") {
            steps {
                checkout scm
                script {
                    def commit = sh(
                        script: 'git rev-parse --short=7 HEAD',
                        returnStdout: true
                    ).trim()
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${commit}"
                    env.IMAGE_NAME = "${env.DOCKERHUB_REPO}:${env.IMAGE_TAG}"
                    echo "Image to build: ${env.IMAGE_NAME}"
                }
            }
        }
        stage("Frontend CI") {
            steps {
                dir('application/client') {
                  sh 'npm ci'
                  catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE'
                  ) {
                    sh 'npm run lint'
                  }
                    sh '''
                        npm run test
                        npm run build
                    '''
                }
            }
        }
        stage("Backend Validation") {
            steps {
                dir('application/server') {
                    sh '''
                        npm ci
                        node --check server.js
                    '''
                }
            }
        }
        stage("Build Docker Image") {
            steps {
                sh '''
                    docker build \
                        -f application/server/dockerfile \
                        -t "$IMAGE_NAME" \
                        application/server
                '''
            }
        }
        stage("Push to DockerHub") {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKERHUB_TOKEN" | docker login \
                            --username "$DOCKERHUB_USER" \
                            --password-stdin
                        docker push "$IMAGE_NAME"
                        docker logout
                    '''
                }
            }
        }
    }
    post {
        success {
            echo "CI successful. Image: ${env.IMAGE_NAME}"
        }
        failure {
            echo "========pipeline execution failed========"
        }
    }
}