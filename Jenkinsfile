
pipeline {
    agent any

    tools {
        nodejs 'NodeJS-7.8.0'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh './scripts/build.sh'
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'CI=true npm test -- --watchAll=false'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    env.APP_PORT = env.BRANCH_NAME == 'main' ? '3000' : '3001'
                    env.IMAGE_TAG = "cicd-lab:${env.BRANCH_NAME}"
                    env.CONTAINER_NAME = "cicd-${env.BRANCH_NAME}"
                }

                sh 'docker build -t ${IMAGE_TAG} .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        -p ${APP_PORT}:${APP_PORT} \
                        -e PORT=${APP_PORT} \
                        ${IMAGE_TAG} npm start
                '''
            }
        }
    }
}
