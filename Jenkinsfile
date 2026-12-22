pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 45, unit: 'MINUTES')
    }

    environment {
        // GitHub Configuration
        GIT_BRANCH = 'main'
        GIT_REPO = 'https://github.com/sndrydv/BlogReact.git'

        // AWS and EKS Configuration
        AWS_REGION = 'ap-south-1'
        EKS_CLUSTER = 'blog-eks'
        K8S_NAMESPACE = 'blog-app'

        // Replace with actual Nexus Docker hosted connector
        REGISTRY = 'YOUR_NEXUS_REGISTRY_HOST:PORT'

        // Docker Image Names
        FRONTEND_IMAGE = 'blog-frontend'
        BACKEND_IMAGE = 'blog-backend'

        // Docker Image Tag
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        // ==========================================
        // 1. CHECKOUT GITHUB REPOSITORY
        // ==========================================
        stage('Checkout') {
            steps {
                echo 'Checking out BlogReact source code...'

                git branch: "${GIT_BRANCH}",
                    url: "${GIT_REPO}"

                sh '''
                    set -e

                    echo "Current Git commit:"
                    git rev-parse --short HEAD

                    echo "Repository structure:"
                    ls -la

                    echo "Checking application directories..."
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
                echo 'Installing frontend and backend dependencies...'

                dir('frontend') {
                    sh '''
                        set -e

                        echo "Node.js version:"
                        node --version

                        echo "NPM version:"
                        npm --version

                        npm ci
                    '''
                }

                dir('backend') {
                    sh '''
                        set -e

                        echo "Node.js version:"
                        node --version

                        echo "NPM version:"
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

                        echo "Running backend Jest tests..."
                        npm test

                        echo "Backend test stage completed."
                    '''
                }
            }
        }

        // ==========================================
        // 4. SONARQUBE ANALYSIS
        // ==========================================
        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube code analysis...'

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

                                    echo "Checking SonarScanner..."

                                    "$SCANNER_HOME/bin/sonar-scanner" --version

                                    echo "Running SonarQube analysis..."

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
                echo 'Waiting for SonarQube Quality Gate result...'

                timeout(time: 5, unit: 'MINUTES') {
                    script {
                        def qualityGate = waitForQualityGate(
                            abortPipeline: true
                        )

                        echo "SonarQube Quality Gate: ${qualityGate.status}"
                    }
                }
            }
        }

        // ==========================================
        // 6. DOCKER BUILD
        // ==========================================
        stage('Docker Build') {
            steps {
                echo 'Building frontend and backend Docker images...'

                sh '''
                    set -e

                    echo "Checking Docker..."
                    docker --version

                    echo "Building frontend image..."
                    docker build \
                      -t ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                      ./frontend

                    echo "Building backend image..."
                    docker build \
                      -t ${BACKEND_IMAGE}:${IMAGE_TAG} \
                      ./backend

                    echo "Docker images created:"
                    docker images
                '''
            }
        }

        // ==========================================
        // 7. TRIVY SECURITY SCAN
        // ==========================================
        stage('Trivy Scan') {
            steps {
                echo 'Scanning Docker images for vulnerabilities...'

                sh '''
                    set -e

                    echo "Checking Trivy..."
                    trivy --config "" --version

                    echo "Scanning frontend image..."

                    trivy --config "" image \
                      --severity HIGH,CRITICAL \
                      --ignore-unfixed \
                      --exit-code 0 \
                      ${FRONTEND_IMAGE}:${IMAGE_TAG}

                    echo "Scanning backend image..."

                    trivy --config "" image \
                      --severity HIGH,CRITICAL \
                      --ignore-unfixed \
                      --exit-code 0 \
                      ${BACKEND_IMAGE}:${IMAGE_TAG}

                    echo "Trivy security scan completed successfully."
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
                    if (env.REGISTRY == 'YOUR_NEXUS_REGISTRY_HOST:PORT') {
                        error('Configure the actual Nexus Docker registry host and port.')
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
                        set -e

                        echo "Logging in to Nexus Docker registry..."

                        echo "$NEXUS_PASS" | docker login \
                          "$REGISTRY" \
                          --username "$NEXUS_USER" \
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

                        echo "Images successfully pushed to Nexus."

                        docker logout "$REGISTRY"
                    '''
                }
            }
        }

        // ==========================================
        // 9. DEPLOY TO AMAZON EKS
        // ==========================================
        stage('Deploy to EKS') {
            steps {
                echo 'Deploying BlogReact application to Amazon EKS...'

                sh '''
                    set -e

                    echo "Checking AWS identity..."
                    aws sts get-caller-identity

                    echo "Updating EKS kubeconfig..."

                    aws eks update-kubeconfig \
                      --region ${AWS_REGION} \
                      --name ${EKS_CLUSTER}

                    echo "Checking EKS connectivity..."
                    kubectl get nodes

                    echo "Checking Kubernetes namespace..."
                    kubectl get namespace ${K8S_NAMESPACE}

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

                    echo "Deployment image updates submitted."
                '''
            }
        }

        // ==========================================
        // 10. DEPLOYMENT VALIDATION
        // ==========================================
        stage('Deployment Validation') {
            steps {
                echo 'Validating BlogReact EKS deployment...'

                sh '''
                    set -e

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

                    echo "Checking Kubernetes deployments..."

                    kubectl get deployments \
                      -n ${K8S_NAMESPACE}

                    echo "Checking deployment images..."

                    kubectl get deployments \
                      -n ${K8S_NAMESPACE} \
                      -o jsonpath='{range .items[*]}{.metadata.name}{": "}{range .spec.template.spec.containers[*]}{.image}{" "}{end}{"\\n"}{end}'

                    echo "BlogReact EKS deployment validation completed."
                '''
            }
        }
    }

    // ==========================================
    // POST BUILD ACTIONS
    // ==========================================
    post {

        success {
            echo 'SUCCESS: BlogReact application deployed successfully to Amazon EKS!'
        }

        failure {
            echo 'FAILURE: BlogReact CI/CD pipeline failed. Check Jenkins console logs.'
        }

        aborted {
            echo 'ABORTED: BlogReact CI/CD pipeline was aborted.'
        }

        always {
            echo 'Cleaning up local Docker images...'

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

            echo 'BlogReact pipeline execution completed.'
        }
    }
}