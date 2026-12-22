pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        EKS_CLUSTER = 'blog-eks'
        K8S_NAMESPACE = 'blog-app'

        REGISTRY = 'YOUR_NEXUS_REGISTRY'
        FRONTEND_IMAGE = 'blog-frontend'
        BACKEND_IMAGE = 'blog-backend'

        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sndrydv/BlogReact.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('frontend') {
                    sh 'npm ci'
                }
                dir('backend') {
                    sh 'npm ci'
                }
            }
        }

        stage('Build and Test') {
            steps {
                dir('frontend') {
                    sh 'npm run build'
                }
                dir('backend') {
                    sh 'npm test'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                      sonar-scanner \
                        -Dsonar.projectKey=BlogReact \
                        -Dsonar.sources=frontend/src,backend
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate(
                        abortPipeline: true
                    )
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                  docker build \
                    -t ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                    ./frontend

                  docker build \
                    -t ${BACKEND_IMAGE}:${IMAGE_TAG} \
                    ./backend
                '''
            }
        }

        stage('Trivy Scan') {
            steps {
                sh '''
                  trivy image \
                    --severity HIGH,CRITICAL \
                    --exit-code 1 \
                    ${FRONTEND_IMAGE}:${IMAGE_TAG}

                  trivy image \
                    --severity HIGH,CRITICAL \
                    --exit-code 1 \
                    ${BACKEND_IMAGE}:${IMAGE_TAG}
                '''
            }
        }

        stage('Push Images to Nexus') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'nexus-creds',
                        usernameVariable: 'NEXUS_USER',
                        passwordVariable: 'NEXUS_PASS'
                    )
                ]) {
                    sh '''
                      echo "$NEXUS_PASS" | docker login \
                        "$REGISTRY" \
                        -u "$NEXUS_USER" \
                        --password-stdin

                      docker tag ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                        ${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG}

                      docker tag ${BACKEND_IMAGE}:${IMAGE_TAG} \
                        ${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG}

                      docker push \
                        ${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG}

                      docker push \
                        ${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG}

                      docker logout "$REGISTRY"
                    '''
                }
            }
        }

        stage('Deploy to EKS') {
            steps {
                sh '''
                  aws eks update-kubeconfig \
                    --region ${AWS_REGION} \
                    --name ${EKS_CLUSTER}

                  kubectl set image deployment/blog-frontend \
                    frontend=${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG} \
                    -n ${K8S_NAMESPACE}

                  kubectl set image deployment/blog-backend \
                    backend=${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG} \
                    -n ${K8S_NAMESPACE}
                '''
            }
        }

        stage('Deployment Validation') {
            steps {
                sh '''
                  kubectl rollout status \
                    deployment/blog-frontend \
                    -n ${K8S_NAMESPACE} \
                    --timeout=180s

                  kubectl rollout status \
                    deployment/blog-backend \
                    -n ${K8S_NAMESPACE} \
                    --timeout=180s

                  kubectl get pods -n ${K8S_NAMESPACE}
                  kubectl get services -n ${K8S_NAMESPACE}
                '''
            }
        }
    }

    post {
        success {
            echo 'Blog application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins logs.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
