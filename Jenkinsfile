
pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 20, unit: 'MINUTES')
    }

    environment {
        CONTAINER_NAME = 'cloudbeaver'
        DOCKER_IMAGE = 'dbeaver/cloudbeaver:latest'
        HOST_PORT = '8978'
        CONTAINER_PORT = '8978'
    }

    stages {

        stage('Check Docker Installation') {
            steps {
                sh '''
                    docker --version
                    docker info
                '''
            }
        }

        stage('Pull CloudBeaver Image') {
            steps {
                sh '''
                    docker pull ${DOCKER_IMAGE}
                '''
            }
        }

        stage('Stop Existing Container') {
            steps {
                sh '''
                    if docker ps -a --format '{{.Names}}' | grep -q "^${CONTAINER_NAME}$"; then
                        docker stop ${CONTAINER_NAME} || true
                        docker rm ${CONTAINER_NAME}
                    fi
                '''
            }
        }

        stage('Deploy CloudBeaver') {
            steps {
                sh '''
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        -p ${HOST_PORT}:${CONTAINER_PORT} \
                        -v cloudbeaver_data:/opt/cloudbeaver/workspace \
                        ${DOCKER_IMAGE}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "Checking CloudBeaver container..."

                    docker ps --filter "name=${CONTAINER_NAME}"

                    sleep 10

                    docker logs --tail 30 ${CONTAINER_NAME}

                    docker inspect -f '{{.State.Status}}' ${CONTAINER_NAME}
                '''
            }
        }
    }

    post {
        success {
            echo 'CloudBeaver deployed successfully!'
            echo 'Access URL: http://192.168.31.184:8978'
        }

        failure {
            echo 'CloudBeaver deployment failed!'
        }

        always {
            echo 'CloudBeaver deployment pipeline completed.'
        }
    }
}
