
pipeline {
    agent any

    environment {
        // AWS and EKS Configuration
        AWS_REGION  = 'ap-south-1'
        EKS_CLUSTER = 'blog-eks'
        K8S_NAMESPACE = 'blog-app'

        // Nexus Docker Registry
        REGISTRY = 'YOUR_NEXUS_REGISTRY'

        // Docker Images
        FRONTEND_IMAGE = 'blog-frontend'
        BACKEND_IMAGE  = 'blog-backend'

        // Docker Image Tag
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        // --------------------------------
        // 1. CHECKOUT SOURCE CODE
        // --------------------------------
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sndrydv/BlogReact.git'
            }
        }

        // --------------------------------
        // 2. INSTALL DEPENDENCIES
        // --------------------------------
        stage('Install Dependencies') {
            steps {
                dir('frontend') {
                    sh '''
                        echo "Checking Node.js installation..."
                        node --version
                        npm --version

                        echo "Installing frontend dependencies..."
                        npm ci
                    '''
                }

                dir('backend') {
                    sh '''
                        echo "Checking backend dependencies..."
                        node --version
                        npm --version

                        echo "Installing backend dependencies..."
                        npm ci
                    '''
                }
            }
        }

        // --------------------------------
        // 3. BUILD AND TEST
        // --------------------------------
        stage('Build and Test') {
            steps {
                dir('frontend') {
                    sh '''
                        echo "Building frontend..."
                        npm run build
                    '''
                }

                dir('backend') {
                    sh '''
                        echo "Running backend tests..."
                        npm test
                    '''
                }
            }
        }

        // --------------------------------
        // 4. SONARQUBE ANALYSIS
        // --------------------------------
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        sonar-scanner \
                          -Dsonar.projectKey=BlogReact \
                          -Dsonar.projectName=BlogReact \
                          -Dsonar.sources=frontend/src,backend \
                          -Dsonar.sourceEncoding=UTF-8
                    '''
                }
            }
        }

        // --------------------------------
        // 5. SONARQUBE QUALITY GATE
        // --------------------------------
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate(
                        abortPipeline: true
                    )
                }
            }
        }

        // --------------------------------
        // 6. DOCKER BUILD
        // --------------------------------
        stage('Docker Build') {
            steps {
                sh '''
                    echo "Building frontend Docker image..."

                    docker build \
                      -t ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                      ./frontend

                    echo "Building backend Docker image..."

                    docker build \
                      -t ${BACKEND_IMAGE}:${IMAGE_TAG} \
                      ./backend

                    docker images
                '''
            }
        }

        // --------------------------------
        // 7. TRIVY SECURITY SCAN
        // --------------------------------
        stage('Trivy Scan') {
            steps {
                sh '''
                    echo "Scanning frontend image..."

                    trivy image \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      ${FRONTEND_IMAGE}:${IMAGE_TAG}

                    echo "Scanning backend image..."

                    trivy image \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      ${BACKEND_IMAGE}:${IMAGE_TAG}
                '''
            }
        }

        // --------------------------------
        // 8. PUSH IMAGES TO NEXUS
        // --------------------------------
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
                        set -e

                        echo "Logging into Nexus..."

                        echo "$NEXUS_PASS" | docker login \
                          "$REGISTRY" \
                          -u "$NEXUS_USER" \
                          --password-stdin

                        echo "Tagging frontend image..."

                        docker tag \
                          ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                          ${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG}

                        echo "Tagging backend image..."

                        docker tag \
                          ${BACKEND_IMAGE}:${IMAGE_TAG} \
                          ${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG}

                        echo "Pushing frontend image..."

                        docker push \
                          ${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG}

                        echo "Pushing backend image..."

                        docker push \
                          ${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG}

                        echo "Images pushed successfully."

                        docker logout "$REGISTRY"
                    '''
                }
            }
        }

        // --------------------------------
        // 9. DEPLOY TO AMAZON EKS
        // --------------------------------
        stage('Deploy to EKS') {
            steps {
                sh '''
                    echo "Updating kubeconfig..."

                    aws eks update-kubeconfig \
                      --region ${AWS_REGION} \
                      --name ${EKS_CLUSTER}

                    echo "Updating frontend deployment..."

                    kubectl set image \
                      deployment/blog-frontend \
                      frontend=${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG} \
                      -n ${K8S_NAMESPACE}

                    echo "Updating backend deployment..."

                    kubectl set image \
                      deployment/blog-backend \
                      backend=${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG} \
                      -n ${K8S_NAMESPACE}
                '''
            }
        }

        // --------------------------------
        // 10. DEPLOYMENT VALIDATION
        // --------------------------------
        stage('Deployment Validation') {
            steps {
                sh '''
                    echo "Validating frontend rollout..."

                    kubectl rollout status \
                      deployment/blog-frontend \
                      -n ${K8S_NAMESPACE} \
                      --timeout=180s

                    echo "Validating backend rollout..."

                    kubectl rollout status \
                      deployment/blog-backend \
                      -n ${K8S_NAMESPACE} \
                      --timeout=180s

                    echo "Checking Kubernetes pods..."

                    kubectl get pods \
                      -n ${K8S_NAMESPACE} \
                      -o wide

                    echo "Checking Kubernetes services..."

                    kubectl get services \
                      -n ${K8S_NAMESPACE}

                    echo "Checking deployments..."

                    kubectl get deployments \
                      -n ${K8S_NAMESPACE}
                '''
            }
        }
    }

    // --------------------------------
    // POST BUILD ACTIONS
    // --------------------------------
    post {
        success {
            echo 'BlogReact application deployed successfully to Amazon EKS!'
        }

        failure {
            echo 'Pipeline failed. Please check Jenkins console logs.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
