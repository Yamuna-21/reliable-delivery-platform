
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'reliable-delivery-platform'
        IMAGE_TAG = "${BUILD_NUMBER}"
        APP_CONTAINER = 'reliable-app'
        APP_NETWORK = 'reliable-delivery-platform_default'
    }

    options {
        timestamps()
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'mvn -B clean test'
            }
            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
            }
        }

        stage('Build Container') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                '''
            }
        }

        stage('Container Security Scan') {
            steps {
                sh '''
                    trivy --timeout 15m image \
                      --exit-code 1 \
                      --severity CRITICAL,HIGH \
                      --ignore-unfixed \
                      ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        stage('Deploy Locally') {
            when {
                expression {
                    env.BRANCH_NAME == 'main' ||
                    env.GIT_BRANCH == 'origin/main'
                }
            }
            steps {
                script {
                    env.OLD_IMAGE_ID = sh(
                        script: "docker inspect --format='{{.Image}}' ${APP_CONTAINER}",
                        returnStdout: true
                    ).trim()

                    try {
                        sh '''
                            docker rm -f ${APP_CONTAINER} || true

                            docker run -d \
                              --name ${APP_CONTAINER} \
                              --network ${APP_NETWORK} \
                              --network-alias app \
                              -p 8080:8080 \
                              -e SPRING_PROFILES_ACTIVE=docker \
                              --restart unless-stopped \
                              ${IMAGE_NAME}:${IMAGE_TAG}
                        '''
                    } catch (err) {
                        sh '''
                            docker rm -f ${APP_CONTAINER} || true

                            docker run -d \
                              --name ${APP_CONTAINER} \
                              --network ${APP_NETWORK} \
                              --network-alias app \
                              -p 8080:8080 \
                              -e SPRING_PROFILES_ACTIVE=docker \
                              --restart unless-stopped \
                              ${OLD_IMAGE_ID}
                        '''
                        error("Deployment failed. Previous application image restored.")
                    }
                }
            }
        }

        stage('Smoke Test') {
            when {
                expression {
                    env.BRANCH_NAME == 'main' ||
                    env.GIT_BRANCH == 'origin/main'
                }
            }
            steps {
                script {
                    try {
                        sh '''
                            for i in $(seq 1 30); do
                                if curl --fail --silent \
                                  http://reliable-app:8080/actuator/health; then
                                    echo "Application is healthy."
                                    exit 0
                                fi
                                sleep 5
                            done

                            echo "Health check failed."
                            exit 1
                        '''
                    } catch (err) {
                        sh '''
                            docker rm -f ${APP_CONTAINER} || true

                            docker run -d \
                              --name ${APP_CONTAINER} \
                              --network ${APP_NETWORK} \
                              --network-alias app \
                              -p 8080:8080 \
                              -e SPRING_PROFILES_ACTIVE=docker \
                              --restart unless-stopped \
                              ${OLD_IMAGE_ID}
                        '''
                        error("Smoke test failed. Previous application image restored.")
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CI, security scan, deployment and smoke test completed.'
        }

        failure {
            echo 'Pipeline failed. Check stage logs and deployment rollback status.'
        }

        always {
            echo "Build ${BUILD_NUMBER} finished with status: ${currentBuild.currentResult}"
        }
    }
}
