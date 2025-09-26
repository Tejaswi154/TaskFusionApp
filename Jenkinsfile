pipeline {
    agent any

    tools {
        nodejs 'NodeJS'  // Assumes NodeJS plugin is installed and configured in Jenkins
        maven 'Maven'    // Assumes Maven plugin is installed and configured in Jenkins
    }

    environment {
        GIT_REPO_URL = 'https://github.com/your-username/TaskFusionApp.git'  // Replace with actual Git repository URL
        GIT_BRANCH = 'main'  // Replace with your branch if different
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: "${GIT_BRANCH}", url: "${GIT_REPO_URL}"
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'  // Skip tests for faster build; remove if tests are needed
                }
            }
        }

        stage('Integrate') {
            steps {
                // Copy frontend build output to backend static resources for serving
                sh 'mkdir -p backend/src/main/resources/static'
                sh 'cp -r frontend/dist/* backend/src/main/resources/static/'
            }
        }

        stage('Deploy Locally') {
            steps {
                // Run the Spring Boot application in the background
                // Note: This assumes MySQL is running locally; activate mysql profile if needed
                dir('backend') {
                    sh 'java -jar target/*.jar --spring.profiles.active=mysql &'  // Use mysql profile; remove for H2
                }
                echo 'Application deployed locally on port 8082. Access at http://localhost:8082'
            }
        }

        // Optional: Uncomment for Docker deployment
        /*
        stage('Build Docker Images') {
            steps {
                dir('backend') {
                    sh 'docker build -t taskfusion-backend .'
                }
                dir('frontend') {
                    sh 'docker build -t taskfusion-frontend .'
                }
            }
        }

        stage('Deploy with Docker') {
            steps {
                // Run containers (assumes Docker Compose or manual run)
                sh 'docker run -d -p 8082:8082 --name backend taskfusion-backend'
                sh 'docker run -d -p 80:80 --name frontend taskfusion-frontend'
                echo 'Applications deployed with Docker. Backend on port 8082, Frontend on port 80'
            }
        }
        */
    }

    post {
        success {
            echo 'Pipeline succeeded! Application is ready for use.'
        }
        failure {
            echo 'Pipeline failed. Check logs for errors.'
        }
    }
}
