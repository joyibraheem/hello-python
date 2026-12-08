pipeline {
    agent any

    environment {
        IMAGE     = 'hello-python'
        CONTAINER = 'hello-python'
        PORTS     = '5000:5000'
    }

    stages {
        stage('Build Image') {
            steps {
                sh 'docker build -t ${IMAGE}:${BUILD_NUMBER} -t ${IMAGE}:latest .'
            }
        }
        stage('Remove Old Container') {
            steps {
                sh 'docker rm -f ${CONTAINER} || true'
            }
        }
        stage('Run Container') {
            steps {
                sh 'docker run -d --name ${CONTAINER} -p ${PORTS} ${IMAGE}:latest'
            }
        }
        stage('Verify') {
            steps {
                sh '''
                    sleep 3
                    docker inspect -f "{{.State.Running}}" ${CONTAINER}
                    docker logs ${CONTAINER}
                '''
            }
        }
    }
}
