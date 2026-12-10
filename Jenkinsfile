pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "bathokoro221/bathos-farm-app:latest"
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code...'
                checkout scm
                sh 'ls -la'
            }
        }
        stage('Build') {
            steps {
                echo 'Building Bathos Farm App...'
                sh 'ls -la'
                sh 'echo "Build step completed - verifying project files"'
                sh 'cat Jenkinsfile'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'test -f Jenkinsfile && echo "Jenkinsfile exists - PASS"'
                sh 'test -f README.md && echo "README exists - PASS"'
                sh 'test -f Dockerfile && echo "Dockerfile exists - PASS"'
            }
        }
        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }
        stage('Docker Push') {
            steps {
                echo 'Pushing Docker image using Jenkins credentials...'
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
                sh 'docker push $DOCKER_IMAGE'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                sh 'docker run -d -p 3000:3000 $DOCKER_IMAGE || echo "Container already running"'
            }
        }
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'Jenkinsfile, Dockerfile, README.md', fingerprint: true
            }
        }
    }
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
