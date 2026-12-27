
pipeline {
    agent any

    stages {

        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }

        stage('Git Checkout') {
            steps {
                echo 'Source code retrieved successfully'
            }
        }

        stage('Build Maven') {
            steps {
                dir('backend') {
                    sh './mvnw clean compile -DskipTests'
                }
            }
        }

        stage('Tests') {
            steps {
                dir('backend') {
                    sh './mvnw test'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    dir('backend') {
                        sh '''
                            ./mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar \
                            -Dsonar.projectKey=DevOps-AppGestionDesProjets
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package') {
            steps {
                dir('backend') {
                    sh './mvnw package -DskipTests'
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh 'npm install'
                    sh 'npm run build'
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    docker build -t akroutmohamedaziz_4act1_travelguard-backend:1.0 ./backend

                    docker build -t akroutmohamedaziz_4act1_travelguard-frontend:1.0 ./frontend
                '''
            }
        }

        stage('Push Docker Images') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USER" --password-stdin

                        docker tag akroutmohamedaziz_4act1_travelguard-backend:1.0 "$DOCKER_USER/akroutmohamedaziz_4act1_travelguard-backend:1.0"

                        docker tag akroutmohamedaziz_4act1_travelguard-frontend:1.0 "$DOCKER_USER/akroutmohamedaziz_4act1_travelguard-frontend:1.0"

                        docker push "$DOCKER_USER/akroutmohamedaziz_4act1_travelguard-backend:1.0"

                        docker push "$DOCKER_USER/akroutmohamedaziz_4act1_travelguard-frontend:1.0"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    export KUBECONFIG=/var/lib/jenkins/.kube/config

                    kubectl apply -f k8s/mysql.yaml
                    kubectl apply -f k8s/backend.yaml
                    kubectl apply -f k8s/frontend.yaml

                    kubectl set image deployment/backend \
                    backend=azizakrout07/akroutmohamedaziz_4act1_travelguard-backend:1.0 \
                    -n devops

                    kubectl set image deployment/frontend \
                    frontend=azizakrout07/akroutmohamedaziz_4act1_travelguard-frontend:1.0 \
                    -n devops

                    kubectl rollout status deployment/backend -n devops
                    kubectl rollout status deployment/frontend -n devops
                '''
            }
        }

    }
}
