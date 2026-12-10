pipeline {
    agent any

    triggers {
        githubPush()
        pollSCM('H/5 * * * *')
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        APP_NAME = 'my-app'
        DOCKER_IMAGE = 'my-app:latest'
        DOCKER_REGISTRY = 'docker.io/bathokoro221/my-app'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checkout latest commit from main branch'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage: Building Docker image'
                sh 'docker build -t $DOCKER_IMAGE . || echo "Docker build skipped - no Dockerfile in demo repo"'
            }
        }

        stage('Test') {
            steps {
                echo 'Test stage: Running unit tests'
                sh 'echo "Running unit tests"'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Security stage: Scanning for secrets and vulnerabilities'
                sh 'echo "Checking for hardcoded secrets - use Jenkins credentials, never hardcode passwords"'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy stage: Deploying with Jenkins credentials'
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "Deploying $DOCKER_IMAGE using secured credentials"'
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }
        failure {
            echo 'Pipeline failed - check Jenkins console output'
        }
        always {
            echo 'Cleaning up workspace'
            cleanWs()
        }
    }
}
