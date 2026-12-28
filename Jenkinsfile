
pipeline {
    agent any

    tools {
        nodejs 'NodeJS-22'
    }

    environment {
        IMAGE_NAME = 'cloud-react-app'
        IMAGE_TAG = "${BUILD_NUMBER}"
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
                                    echo "Checking Java..."
                                    java -version

                                    echo "Checking SonarScanner..."
                                    ${scannerHome}/bin/sonar-scanner --version

                                    echo "Running SonarQube Analysis..."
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
