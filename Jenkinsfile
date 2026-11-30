
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'reliable-delivery-platform'
        IMAGE_TAG = "${BUILD_NUMBER}"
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
                sh '''
                    mvn -B clean test
                '''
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
                sh '''
                    mvn -B package -DskipTests
                '''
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
                    command -v trivy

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
                expression { false }
            }
            steps {
                echo 'Deployment temporarily disabled.'
                echo 'CI and security validation only.'
            }
        }

        stage('Smoke Test') {
            when {
                expression { false }
            }
            steps {
                echo 'Smoke testing will be enabled after deployment configuration.'
            }
        }
    }

    post {
        success {
            echo '''
                Pipeline completed successfully:
                - Checkout
                - Unit Tests
                - Package
                - Container Build
                - Trivy Security Scan
                Deployment and Smoke Test are temporarily disabled.
            '''
        }

        failure {
            echo 'Pipeline failed. Review the stage logs and fix the reported issue.'
        }

        always {
            echo "Build ${BUILD_NUMBER} finished with status: ${currentBuild.currentResult}"
        }
    }
}
