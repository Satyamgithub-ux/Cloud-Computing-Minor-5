
pipeline {
    agent any

    tools {
        nodejs 'NodeJS-22'
    }

    environment {
        IMAGE_NAME = 'cloud-react-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('react-app') {
                    sh 'npm ci'
                }
            }
        }

        stage('Lint') {
            steps {
                dir('react-app') {
                    sh 'npm run lint'
                }
            }
        }

        stage('Build React Application') {
            steps {
                dir('react-app') {
                    sh 'npm run build'
                }
            }
        }

        stage('Docker Build') {
            steps {
                withEnv(["PATH+DOCKER=/Users/satyam/.docker/bin"]) {
                    sh '''
                        echo "Checking Docker installation..."
                        docker --version

                        echo "Building Docker image..."
                        docker build \
                            -t ${IMAGE_NAME}:${IMAGE_TAG} \
                            -f react-app/Dockerfile \
                            react-app
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }

        failure {
            echo 'CI Pipeline failed. Check the console output.'
        }
    }
}
