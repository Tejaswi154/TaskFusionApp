pipeline {
    agent any

    tools {
        maven 'Maven 3.9.9'
        jdk 'JDK 21'
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/Tejaswi154/TaskFusionApp'
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    bat 'npm install'
                    bat 'npm run build'
                }
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend') {
                    bat 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Integrate Frontend into Backend') {
            steps {
                bat 'xcopy /E /I frontend\\build backend\\src\\main\\resources\\static'
            }
        }

        stage('Deploy Backend') {
            steps {
                dir('backend') {
                    bat 'java -jar target\\your-backend.jar'
                }
            }
        }
    }

    post {
        success {
            echo '✅ Build and deployment SUCCESSFUL!'
        }
        failure {
            echo '❌ Build FAILED. Check logs.'
        }
    }
}
