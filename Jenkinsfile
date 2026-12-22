pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 45, unit: 'MINUTES')
    }

    environment {
        // GitHub
        GIT_BRANCH = 'main'
        GIT_REPO = 'https://github.com/sndrydv/BlogReact.git'

        // AWS EKS
        AWS_REGION = 'ap-south-1'
        EKS_CLUSTER = 'blog-eks'
        K8S_NAMESPACE = 'blog-app'

        // Nexus Docker Hosted Registry
        REGISTRY = '13.207.2.90:8082'
        IMAGE_TAG = "${BUILD_NUMBER}"

        // Docker Images
        FRONTEND_IMAGE = 'blog-frontend'
        BACKEND_IMAGE = 'blog-backend'

        // Jenkins build number
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        // ==========================================
        // 1. CHECKOUT
        // ==========================================
        stage('Checkout') {
            steps {
                echo 'Checking out BlogReact source code...'

                git branch: "${GIT_BRANCH}",
                    url: "${GIT_REPO}"

                sh '''
                    set -e

                    echo "Git commit:"
                    git rev-parse --short HEAD

                    echo "Repository structure:"
                    ls -la

                    test -d frontend
                    test -d backend
                '''
            }
        }

        // ==========================================
        // 2. INSTALL DEPENDENCIES
        // ==========================================
        stage('Install Dependencies') {
            steps {
                echo 'Installing application dependencies...'

                dir('frontend') {
                    sh '''
                        set -e
                        node --version
                        npm --version
                        npm ci
                    '''
                }

                dir('backend') {
                    sh '''
                        set -e
                        node --version
                        npm --version
                        npm ci
                    '''
                }
            }
        }

        // ==========================================
        // 3. BUILD AND TEST
        // ==========================================
        stage('Build and Test') {
            steps {
                echo 'Building frontend and testing backend...'

                dir('frontend') {
                    sh '''
                        set -e
                        echo "Building React frontend..."
                        npm run build
                        echo "Frontend build completed."
                    '''
                }

                dir('backend') {
                    sh '''
                        set -e
                        echo "Running backend tests..."
                        npm test
                        echo "Backend tests completed."
                    '''
                }
            }
        }

        // ==========================================
        // 4. SONARQUBE ANALYSIS
        // ==========================================
        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube analysis...'

                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        withCredentials([
                            string(
                                credentialsId: 'sonar-token',
                                variable: 'SONAR_TOKEN'
                            )
                        ]) {
                            withEnv(["SCANNER_HOME=${scannerHome}"]) {
                                sh '''
                                    set -e

                                    "$SCANNER_HOME/bin/sonar-scanner" \
                                      --version

                                    "$SCANNER_HOME/bin/sonar-scanner" \
                                      -Dsonar.projectKey=BlogReact \
                                      -Dsonar.projectName=BlogReact \
                                      -Dsonar.sources=frontend/src,backend \
                                      -Dsonar.sourceEncoding=UTF-8 \
                                      -Dsonar.exclusions='**/node_modules/**,**/dist/**,**/coverage/**' \
                                      -Dsonar.token="$SONAR_TOKEN"

                                    echo "SonarQube analysis completed."
                                '''
                            }
                        }
                    }
                }
            }
        }

        // ==========================================
        // 5. SONARQUBE QUALITY GATE
        // ==========================================
        stage('Quality Gate') {
            steps {
                echo 'Waiting for SonarQube Quality Gate...'

                timeout(time: 5, unit: 'MINUTES') {
                    script {
                        def qualityGate = waitForQualityGate(
                            abortPipeline: true
                        )

                        echo "Quality Gate: ${qualityGate.status}"
                    }
                }
            }
        }

        // ==========================================
        // 6. DOCKER BUILD
        // ==========================================
        stage('Docker Build') {
            steps {
                echo 'Building frontend and backend images...'

                sh '''
                    set -e

                    docker --version

                    echo "Building frontend..."
                    docker build --pull \
                      -t ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                      ./frontend

                    echo "Building backend..."
                    docker build --pull \
                      -t ${BACKEND_IMAGE}:${IMAGE_TAG} \
                      ./backend

                    echo "Created Docker images:"
                    docker images
                '''
            }
        }

        // ==========================================
        // 7. TRIVY SECURITY SCAN
        // ==========================================
        stage('Trivy Scan') {
            steps {
                echo 'Scanning Docker images with Trivy...'

                sh '''
                    set -e

                    echo "Checking Trivy..."
                    trivy --version

                    echo "Scanning frontend image..."

                    trivy image \
                      --severity HIGH,CRITICAL \
                      --ignore-unfixed \
                      --exit-code 0 \
                      ${FRONTEND_IMAGE}:${IMAGE_TAG}

                    echo "Scanning backend image..."

                    trivy image \
                      --severity HIGH,CRITICAL \
                      --ignore-unfixed \
                      --exit-code 0 \
                      ${BACKEND_IMAGE}:${IMAGE_TAG}

                    echo "Trivy security scan completed."
                '''
            }
        }

        // ==========================================
        // 8. PUSH IMAGES TO NEXUS
        // ==========================================
        stage('Push Images to Nexus') {
            steps {
                echo 'Pushing Docker images to Nexus registry...'

                script {
                    if (!env.REGISTRY?.trim() ||
                        env.REGISTRY.contains('http://13.207.2.90:8081/repository/blog-docker/') ||
                        env.REGISTRY == '13.207.2.90:8082/v2' ||
                        env.REGISTRY.startsWith('http://') ||
                        env.REGISTRY.startsWith('https://')) {

                        error(
                            'Configure the actual Nexus Docker hosted connector in REGISTRY. Use hostname:port without a URL scheme.'
                        )
                    }
                }

                withCredentials([
                    usernamePassword(
                        credentialsId: 'nexus-creds',
                        usernameVariable: 'NEXUS_USER',
                        passwordVariable: 'NEXUS_PASS'
                    )
                ]) {
                    sh '''
                        set -eu
                        set +x

                        echo "Logging in to Nexus..."

                        echo "$NEXUS_PASS" | docker login "$REGISTRY" \
                          --username "$NEXUS_USER" \
                          --password-stdin

                        trap 'docker logout "$REGISTRY" >/dev/null 2>&1 || true' EXIT

                        echo "Tagging frontend image..."

                        docker tag \
                          "${FRONTEND_IMAGE}:${IMAGE_TAG}" \
                          "${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG}"

                        echo "Tagging backend image..."

                        docker tag \
                          "${BACKEND_IMAGE}:${IMAGE_TAG}" \
                          "${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG}"

                        echo "Pushing frontend image..."

                        docker push \
                          "${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG}"

                        echo "Pushing backend image..."

                        docker push \
                          "${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG}"

                        echo "Both Docker images pushed successfully."
                    '''
                }
            }
        }

        // ==========================================
        // 9. AWS AND EKS VALIDATION
        // ==========================================
        stage('AWS and EKS Validation') {
            steps {
                echo 'Validating AWS credentials and EKS connectivity...'

                sh '''
                    set -e

                    echo "Checking AWS CLI..."
                    aws --version

                    echo "Checking IAM Role..."
                    aws sts get-caller-identity

                    echo "Checking EKS Cluster..."
                    aws eks describe-cluster \
                      --region ${AWS_REGION} \
                      --name ${EKS_CLUSTER} \
                      --query "cluster.status" \
                      --output text

                    echo "Configuring Kubernetes..."
                    aws eks update-kubeconfig \
                      --region ${AWS_REGION} \
                      --name ${EKS_CLUSTER}

                    echo "Checking Kubernetes access..."
                    kubectl get pods -n ${K8S_NAMESPACE}

                    echo "Checking deployments..."
                    kubectl get deployments -n ${K8S_NAMESPACE}

                    echo "AWS and EKS validation successful."
                '''
            }
        }
        stage('Prepare Kubernetes Namespace') {
            steps {
                echo 'Preparing Kubernetes namespace...'

                sh '''
                    set -e

                    echo "Checking namespace..."

                if ! kubectl get namespace ${K8S_NAMESPACE} >/dev/null 2>&1; then
                    echo "Creating namespace ${K8S_NAMESPACE}..."
                    kubectl create namespace ${K8S_NAMESPACE}
                else
                    echo "Namespace already exists."
                fi

                echo "Namespace verification:"
                kubectl get namespace ${K8S_NAMESPACE}

                echo "Existing deployments:"
                kubectl get deployments -n ${K8S_NAMESPACE}
                '''
            }
        }

        // ==========================================
        // 10. DEPLOY TO AMAZON EKS
        // ==========================================
        stage('Deploy Kubernetes Manifests') {
            steps {
                echo 'Creating Kubernetes resources...'

                sh '''
                    set -e

                    echo "Applying ConfigMap..."
                    kubectl apply -f k8s/configmap.yaml -n ${K8S_NAMESPACE}

                    echo "Applying Secret..."
                    kubectl apply -f k8s/secret.yaml -n ${K8S_NAMESPACE}

                    echo "Applying Frontend Deployment..."
                    kubectl apply -f k8s/frontend-deployment.yaml -n ${K8S_NAMESPACE}

                    echo "Applying Frontend Service..."
                    kubectl apply -f k8s/frontend-service.yaml -n ${K8S_NAMESPACE}

                    echo "Applying Backend Deployment..."
                    kubectl apply -f k8s/backend-deployment.yaml -n ${K8S_NAMESPACE}

                    echo "Applying Backend Service..."
                    kubectl apply -f k8s/backend-service.yaml -n ${K8S_NAMESPACE}

                    echo "Applying Ingress..."
                    kubectl apply -f k8s/ingress.yaml -n ${K8S_NAMESPACE}

                    echo "Checking Kubernetes resources..."
                    kubectl get deployments -n ${K8S_NAMESPACE}
                    kubectl get services -n ${K8S_NAMESPACE}
                    kubectl get pods -n ${K8S_NAMESPACE}
                '''
            }
        }
        // ==========================================
        // 10. DEPLOY TO AMAZON EKS
        // ==========================================
        stage('Deploy to EKS') {
            steps {
                echo 'Deploying BlogReact to Amazon EKS...'

                sh '''
                    set -e

                    echo "Checking Kubernetes connectivity..."
                    kubectl get deployments -n ${K8S_NAMESPACE}

                    echo "Updating frontend deployment..."

                    kubectl set image deployment/blog-frontend \
                      frontend=${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG} \
                      -n ${K8S_NAMESPACE}

                    echo "Updating backend deployment..."

                    kubectl set image \
                      deployment/blog-backend \
                      backend=${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG} \
                      -n ${K8S_NAMESPACE}

                    echo "Deployment updates submitted."
                '''
            }
        }

        // ==========================================
        // 11. DEPLOYMENT VALIDATION
        // ==========================================
        stage('Deployment Validation') {
            steps {
                echo 'Validating EKS deployments...'

                sh '''
                    set -e

                    echo "Validating frontend rollout..."

                    kubectl rollout status \
                      deployment/blog-frontend \
                      -n ${K8S_NAMESPACE} \
                      --timeout=300s

                    echo "Validating backend rollout..."

                    kubectl rollout status \
                      deployment/blog-backend \
                      -n ${K8S_NAMESPACE} \
                      --timeout=300s

                    echo "Checking pods..."
                    kubectl get pods \
                      -n ${K8S_NAMESPACE} \
                      -o wide

                    echo "Checking services..."
                    kubectl get services \
                      -n ${K8S_NAMESPACE}

                    echo "Checking deployments..."
                    kubectl get deployments \
                      -n ${K8S_NAMESPACE}

                    echo "Checking deployed image versions..."

                    kubectl get deployments \
                      -n ${K8S_NAMESPACE} \
                      -o jsonpath='{range .items[*]}{.metadata.name}{": "}{range .spec.template.spec.containers[*]}{.image}{" "}{end}{"\\n"}{end}'

                    echo "BlogReact deployment validation completed."
                '''
            }
        }
    }

    // ==========================================
    // POST BUILD ACTIONS
    // ==========================================
    post {

        success {
            echo 'SUCCESS: BlogReact deployed successfully to Amazon EKS!'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check Jenkins console logs.'
        }

        aborted {
            echo 'ABORTED: Pipeline execution was aborted.'
        }

        always {
            echo 'Cleaning local Docker images...'

            sh '''
                docker image rm \
                  ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                  ${BACKEND_IMAGE}:${IMAGE_TAG} \
                  2>/dev/null || true

                docker image rm \
                  ${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG} \
                  ${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG} \
                  2>/dev/null || true
            '''

            echo 'Pipeline execution completed.'
        }
    }
}
