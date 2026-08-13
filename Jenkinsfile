pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '560617058363'

        BACKEND_REPO = 'three-tier-backend'
        FRONTEND_REPO = 'three-tier-frontend'

        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"

        BACKEND_IMAGE = "${ECR_REGISTRY}/${BACKEND_REPO}:${BUILD_NUMBER}"
        FRONTEND_IMAGE = "${ECR_REGISTRY}/${FRONTEND_REPO}:${BUILD_NUMBER}"

        KUBECONFIG = '/var/lib/jenkins/.kube/config'

        BACKEND_API_URL = 'http://ab2b8a6a34b67471494997851c808863-512360804.ap-south-1.elb.amazonaws.com:5000'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Backend Image') {
            steps {
                sh '''
                    docker build \
                    -t ${BACKEND_IMAGE} \
                    ./backend
                '''
            }
        }

        stage('Build Frontend Image') {
            steps {
                sh '''
                    docker build \
                    --build-arg REACT_APP_API_URL=${BACKEND_API_URL} \
                    -t ${FRONTEND_IMAGE} \
                    ./frontend/react-todo
                '''
            }
        }

        stage('Login to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password \
                    --region ${AWS_REGION} | \
                    docker login \
                    --username AWS \
                    --password-stdin ${ECR_REGISTRY}
                '''
            }
        }

        stage('Push Backend Image') {
            steps {
                sh '''
                    docker push ${BACKEND_IMAGE}
                '''
            }
        }

        stage('Push Frontend Image') {
            steps {
                sh '''
                    docker push ${FRONTEND_IMAGE}
                '''
            }
        }

        stage('Deploy Backend') {
            steps {
                sh '''
                    kubectl --kubeconfig ${KUBECONFIG} \
                    set image deployment/backend \
                    backend=${BACKEND_IMAGE}
                '''
            }
        }

        stage('Deploy Frontend') {
            steps {
                sh '''
                    kubectl --kubeconfig ${KUBECONFIG} \
                    set image deployment/frontend \
                    frontend=${FRONTEND_IMAGE}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl --kubeconfig ${KUBECONFIG} \
                    rollout status deployment/backend --timeout=180s

                    kubectl --kubeconfig ${KUBECONFIG} \
                    rollout status deployment/frontend --timeout=180s

                    kubectl --kubeconfig ${KUBECONFIG} \
                    get pods

                    kubectl --kubeconfig ${KUBECONFIG} \
                    get svc
                '''
            }
        }
    }

    post {
        success {
            echo '========================================='
            echo ' CI/CD DEPLOYMENT SUCCESSFUL'
            echo '========================================='
        }

        failure {
            echo '========================================='
            echo ' CI/CD DEPLOYMENT FAILED'
            echo ' Check Jenkins Console Output'
            echo '========================================='
        }
    }
}
