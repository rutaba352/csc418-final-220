pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        IMAGE_NAME = 'shopcalc-220'
        CONTAINER_NAME = 'shopcalc-220'
        APP_PORT = '8220'
        CONTAINER_PORT = '8080'
        REG_NO = 'FA23-BSE-220'
    }

    stages {

        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package JAR') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar',
                                 fingerprint: true
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Approval') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: 'Approve deployment of ShopCalc?',
                          ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f ${CONTAINER_NAME} 2>/dev/null || true

                    docker run -d \
                      --name ${CONTAINER_NAME} \
                      --restart unless-stopped \
                      -p ${APP_PORT}:${CONTAINER_PORT} \
                      -e REG_NO=${REG_NO} \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    sleep 5

                    RESULT1=$(curl -fsS "http://localhost:${APP_PORT}/score?x=5")
                    RESULT2=$(curl -fsS "http://localhost:${APP_PORT}/score?x=10")

                    echo "Score for x=5: $RESULT1"
                    echo "Score for x=10: $RESULT2"

                    test "$RESULT1" = "42"
                    test "$RESULT2" = "72"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: ShopCalc pipeline completed and deployment is healthy.'
        }

        failure {
            echo 'FAILURE: ShopCalc pipeline failed. Check the failed stage.'
        }

        always {
            sh '''
                docker image prune -f || true
            '''
        }
    }
}
