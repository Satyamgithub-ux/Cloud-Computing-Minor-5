
pipeline {
    agent any

    tools {
        nodejs 'NodeJS-22'
    }

    environment {
        IMAGE_NAME = 'cloud-react-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
        DOCKERHUB_USERNAME = 'saxyamdevopsdocker'
        JAVA_HOME = '/opt/homebrew/opt/openjdk@21'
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

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool(
                        name: 'SonarScanner',
                        type: 'hudson.plugins.sonar.SonarRunnerInstallation'
                    )

                    withSonarQubeEnv('SonarQube-Local') {
                        withEnv(["PATH+JAVA=${JAVA_HOME}/bin"]) {
                            dir('react-app') {
                                sh """
                                    java -version
                                    ${scannerHome}/bin/sonar-scanner
                                """
                            }
                        }
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build') {
            steps {
                withEnv(["PATH+DOCKER=/Users/satyam/.docker/bin"]) {
                    sh '''
                        docker build \
                            -t ${IMAGE_NAME}:${IMAGE_TAG} \
                            -f react-app/Dockerfile \
                            react-app
                    '''
                }
            }
        }

        stage('Trivy Security Scan') {
            steps {
                withEnv(["PATH+DOCKER=/Users/satyam/.docker/bin"]) {
                    sh '''
                        /opt/homebrew/bin/trivy image \
                            --severity HIGH,CRITICAL \
                            --exit-code 0 \
                            ${IMAGE_NAME}:${IMAGE_TAG}
                    '''
                }
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    withEnv(["PATH+DOCKER=/Users/satyam/.docker/bin"]) {
                        sh '''
                            echo "$DOCKER_PASS" | docker login \
                                -u "$DOCKER_USER" --password-stdin

                            docker tag ${IMAGE_NAME}:${IMAGE_TAG} \
                                ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}

                            docker push \
                                ${DOCKER_USER}/${IMAGE_NAME}:${IMAGE_TAG}

                            docker logout
                        '''
                    }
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
