pipeline {
    agent any

    environment {
        IMAGE_NAME = "nginx:latest"
        CONTAINER_NAME = "practical9-container"
    }

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Cloning GitHub repository...'
git branch: 'main', url: 'https://github.com/Vivek33033/practical_9.git'            }
        }

        stage('Pull Official Docker Image') {
            steps {
                echo 'Pulling official nginx image...'
                bat 'docker pull %IMAGE_NAME%'
            }
        }

        stage('Stop and Remove Old Container') {
            steps {
                echo 'Stopping old container if exists...'
                bat '''
                docker stop %CONTAINER_NAME% || exit /b 0
                docker rm %CONTAINER_NAME% || exit /b 0
                '''
            }
        }

        stage('Run New Docker Container') {
            steps {
                echo 'Running new nginx container...'
                bat 'docker run -d --name %CONTAINER_NAME% -p 8081:80 %IMAGE_NAME%'
            }
        }

        stage('Deploy Project Files to Container') {
            steps {
                echo 'Copying project files into nginx container...'
                bat 'docker cp index.html %CONTAINER_NAME%:/usr/share/nginx/html/index.html'
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Deployment completed successfully!'
                bat 'docker ps'
            }
        }
    }

    post {
        success {
            echo 'Practical 9 pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check logs.'
        }
    }
}