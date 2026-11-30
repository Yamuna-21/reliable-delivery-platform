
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
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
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
            steps {
                script {
                    // Remember the currently deployed image.
                    env.OLD_IMAGE_ID = sh(
                        script: "docker inspect --format='{{.Image}}' ${APP_CONTAINER}",
                        returnStdout: true
                    ).trim()

                    // Start the new version as a temporary candidate.
                    sh '''
                        docker rm -f reliable-app-candidate || true

                        docker run -d \
                          --name reliable-app-candidate \
                          --network ${APP_NETWORK} \
                          -e SPRING_PROFILES_ACTIVE=docker \
                          ${IMAGE_NAME}:${IMAGE_TAG}
                    '''

                    // Test the candidate before replacing production.
                    sh '''
                        for i in $(seq 1 30); do
                            if curl --fail --silent \
                              http://reliable-app-candidate:8080/actuator/health; then
                                echo "Candidate application is healthy."
                                exit 0
                            fi
                            sleep 5
                        done

                        echo "Candidate health check failed."
                        exit 1
                    '''

                    // Candidate passed. Replace the running application.
                    sh '''
                        docker rm -f reliable-app-candidate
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
                }
            }
        }

        stage('Smoke Test') {
            steps {
                script {
                    try {
                        sh '''
                            for i in $(seq 1 30); do
                                if curl --fail --silent \
                                  http://reliable-app:8080/actuator/health; then
                                    echo "Production smoke test passed."
                                    exit 0
                                fi
                                sleep 5
                            }

                            echo "Production smoke test failed."
                            exit 1
                        '''
                    } catch (err) {
                        echo 'Smoke test failed. Restoring previous application image.'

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

                        error('Deployment smoke test failed. Previous image restored.')
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Tests, build, security scan, deployment and smoke test passed.'
        }
        failure {
            echo 'PIPELINE FAILED: Check the failed stage and deployment status.'
        }
        always {
            sh 'docker rm -f reliable-app-candidate || true'
            echo "Build ${BUILD_NUMBER} finished: ${currentBuild.currentResult}"
        }
    }
}
