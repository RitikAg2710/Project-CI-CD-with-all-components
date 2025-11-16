pipeline {
    agent any

    environment {
        DOCKER_CREDS = credentials('dockerhub-creds')
        SLACK_HOOK = credentials('slack-webhook')
        IMAGE = "ritik/myapp"
    }

    stages {

        stage('Checkout') {
            steps {
                echo "Branch: ${GIT_BRANCH}"
                checkout scm
            }
        }

        stage('JUnit Tests') {
            steps {
                sh 'mvn clean test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                docker build -t ${IMAGE}:${GIT_COMMIT} .
                docker build -t ${IMAGE}:latest .
                """
            }
        }

        stage('Push Docker Image') {
            steps {
                sh """
                echo "${DOCKER_CREDS_PSW}" | docker login -u "${DOCKER_CREDS_USR}" --password-stdin
                docker push ${IMAGE}:${GIT_COMMIT}
                docker push ${IMAGE}:latest
                """
            }
        }

        stage('Deploy to EKS') {
            steps {
                sh """
                aws eks update-kubeconfig --region ap-south-1 --name myCluster
                kubectl set image deployment/myapp-deployment myapp=${IMAGE}:${GIT_COMMIT}
                kubectl rollout status deployment/myapp-deployment
                """
            }
        }
    }

    post {
        success {
            slackSend webhookUrl: SLACK_HOOK, message: "SUCCESS: ${JOB_NAME} #${BUILD_NUMBER}"
        }
        failure {
            slackSend webhookUrl: SLACK_HOOK, message: "FAILED: ${JOB_NAME} #${BUILD_NUMBER}"
        }
    }
}
