pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 45, unit: 'MINUTES')
    }

    environment {
        GIT_BRANCH = 'main'
        GIT_REPO = 'https://github.com/sndrydv/BlogReact.git'

        AWS_REGION = 'ap-south-1'
        EKS_CLUSTER = 'blog-eks'
        K8S_NAMESPACE = 'blog-app'

        REGISTRY = '13.207.2.90:8082'

        FRONTEND_IMAGE = 'blog-frontend'
        BACKEND_IMAGE = 'blog-backend'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out BlogReact source code...'
                git branch: "${GIT_BRANCH}", url: "${GIT_REPO}"

                sh '''
                    set -e
                    git rev-parse --short HEAD
                    ls -la
                    test -d frontend
                    test -d backend
                    test -d k8s
                '''
            }
        }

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

        stage('Build and Test') {
            steps {
                echo 'Building frontend and testing backend...'

                dir('frontend') {
                    sh '''
                        set -e
                        npm run build
                    '''
                }

                dir('backend') {
                    sh '''
                        set -e
                        npm test
                    '''
                }
            }
        }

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
                                      -Dsonar.projectKey=BlogReact \
                                      -Dsonar.projectName=BlogReact \
                                      -Dsonar.sources=frontend/src,backend \
                                      -Dsonar.sourceEncoding=UTF-8 \
                                      -Dsonar.exclusions='**/node_modules/**,**/dist/**,**/coverage/**' \
                                      -Dsonar.token="$SONAR_TOKEN"
                                '''
                            }
                        }
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                echo 'Waiting for SonarQube Quality Gate...'

                timeout(time: 5, unit: 'MINUTES') {
                    script {
                        def qualityGate = waitForQualityGate(abortPipeline: true)
                        echo "Quality Gate: ${qualityGate.status}"
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building frontend and backend images...'

                sh '''
                    set -e
                    docker --version

                    docker build --pull \
                      -t ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                      ./frontend

                    docker build --pull \
                      -t ${BACKEND_IMAGE}:${IMAGE_TAG} \
                      ./backend

                    docker images
                '''
            }
        }

        stage('Trivy Scan') {
            steps {
                echo 'Scanning Docker images with Trivy...'

                sh '''
                    set -e
                    trivy --version

                    trivy image \
                      --severity HIGH,CRITICAL \
                      --ignore-unfixed \
                      --exit-code 0 \
                      ${FRONTEND_IMAGE}:${IMAGE_TAG}

                    trivy image \
                      --severity HIGH,CRITICAL \
                      --ignore-unfixed \
                      --exit-code 0 \
                      ${BACKEND_IMAGE}:${IMAGE_TAG}
                '''
            }
        }

        stage('Push Images to Nexus') {
            steps {
                echo 'Pushing Docker images to Nexus registry...'

                script {
                    if (!env.REGISTRY?.trim() ||
                        env.REGISTRY == '13.207.2.90:8082/v2' ||
                        env.REGISTRY.startsWith('http://') ||
                        env.REGISTRY.startsWith('https://')) {
                        error('REGISTRY must be the Nexus Docker connector hostname:port, without scheme or /v2.')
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

                        echo "$NEXUS_PASS" | docker login "$REGISTRY" \
                          --username "$NEXUS_USER" \
                          --password-stdin

                        trap 'docker logout "$REGISTRY" >/dev/null 2>&1 || true' EXIT

                        docker tag \
                          "${FRONTEND_IMAGE}:${IMAGE_TAG}" \
                          "${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG}"

                        docker tag \
                          "${BACKEND_IMAGE}:${IMAGE_TAG}" \
                          "${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG}"

                        docker push "${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG}"
                        docker push "${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG}"
                    '''
                }
            }
        }

        stage('AWS and EKS Validation') {
            steps {
                echo 'Validating AWS credentials and EKS connectivity...'

                sh '''
                    set -e

                    aws --version
                    aws sts get-caller-identity

                    aws eks describe-cluster \
                      --region ${AWS_REGION} \
                      --name ${EKS_CLUSTER} \
                      --query "cluster.status" \
                      --output text

                    aws eks update-kubeconfig \
                      --region ${AWS_REGION} \
                      --name ${EKS_CLUSTER}

                    kubectl auth can-i get deployments \
                      --namespace ${K8S_NAMESPACE}

                    echo "AWS and EKS validation completed."
                '''
            }
        }

        stage('Prepare Kubernetes Namespace') {
            steps {
                echo 'Preparing Kubernetes namespace...'

                sh '''
                    set -e
                    kubectl apply -f k8s/namespace.yaml
                    kubectl get namespace ${K8S_NAMESPACE}
                '''
            }
        }

        stage('Deploy Kubernetes Manifests') {
            steps {
                echo 'Deploying BlogReact Kubernetes manifests...'

                sh '''
                    set -e

                    echo "Applying ConfigMap..."
                    kubectl apply -f k8s/configmap.yaml \
                      -n ${K8S_NAMESPACE}

                    echo "Applying Secret..."
                    kubectl apply -f k8s/secret.yaml \
                      -n ${K8S_NAMESPACE}

                    echo "Applying frontend deployment..."
                    kubectl apply -f k8s/frontend-deployment.yaml \
                      -n ${K8S_NAMESPACE}

                    echo "Applying frontend service..."
                    kubectl apply -f k8s/frontend-service.yaml \
                      -n ${K8S_NAMESPACE}

                    echo "Applying backend deployment..."
                    kubectl apply -f k8s/backend-deployment.yaml \
                      -n ${K8S_NAMESPACE}

                    echo "Applying backend service..."
                    kubectl apply -f k8s/backend-service.yaml \
                      -n ${K8S_NAMESPACE}

                    echo "Applying ingress..."
                    kubectl apply -f k8s/ingress.yaml \
                      -n ${K8S_NAMESPACE}

                    echo "Checking Kubernetes resources..."
                    kubectl get deployments -n ${K8S_NAMESPACE}
                    kubectl get services -n ${K8S_NAMESPACE}
                    kubectl get pods -n ${K8S_NAMESPACE}

                    echo "Kubernetes manifests applied successfully."
                '''
            }
        }

        stage('Deploy to EKS') {
            steps {
                echo 'Updating BlogReact application images in Amazon EKS...'

                sh '''
                    set -e

                    kubectl get deployments -n ${K8S_NAMESPACE}

                    kubectl set image \
                      deployment/blog-frontend \
                      frontend=${REGISTRY}/${FRONTEND_IMAGE}:${IMAGE_TAG} \
                      -n ${K8S_NAMESPACE}

                    kubectl set image \
                      deployment/blog-backend \
                      backend=${REGISTRY}/${BACKEND_IMAGE}:${IMAGE_TAG} \
                      -n ${K8S_NAMESPACE}

                    echo "Deployment image updates submitted."
                '''
            }
        }

        stage('Deployment Validation') {
            steps {
                echo 'Validating EKS deployments...'

                sh '''
                    set -e

                    kubectl rollout status \
                      deployment/blog-frontend \
                      -n ${K8S_NAMESPACE} \
                      --timeout=180s

                    kubectl rollout status \
                      deployment/blog-backend \
                      -n ${K8S_NAMESPACE} \
                      --timeout=180s

                    kubectl get pods -n ${K8S_NAMESPACE} -o wide
                    kubectl get services -n ${K8S_NAMESPACE}
                    kubectl get deployments -n ${K8S_NAMESPACE}

                    kubectl get deployments \
                      -n ${K8S_NAMESPACE} \
                      -o jsonpath='{range .items[*]}{.metadata.name}{": "}{range .spec.template.spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'

                    echo "BlogReact deployment validation completed."
                '''
            }
        }
    }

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
