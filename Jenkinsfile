
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'sonushree156/maven-helloworld'
        DOCKER_EXE = 'C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading project from GitHub'
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                echo 'Building Maven project'
                bat 'mvn clean package -DskipTests'
            }
        }

        stage('Check Docker') {
            steps {
                echo 'Checking Docker installation'
                bat '"%DOCKER_EXE%" version'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                bat '"%DOCKER_EXE%" build -t %DOCKER_IMAGE%:latest .'
            }
        }

        stage('Docker Login') {
            steps {
                echo 'Logging in to Docker Hub'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    script {
                        writeFile(
                            file: 'docker-password.txt',
                            text: env.DOCKER_PASS
                        )
                    }

                    bat '''
                        "%DOCKER_EXE%" login -u "%DOCKER_USER%" --password-stdin < docker-password.txt

                        if errorlevel 1 (
                            del /f /q docker-password.txt
                            exit /b 1
                        )

                        del /f /q docker-password.txt
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Pushing image to Docker Hub'
                bat '"%DOCKER_EXE%" push %DOCKER_IMAGE%:latest'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image pushed to Docker Hub!'
        }

        failure {
            echo 'FAILED: Check Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
