pipeline {
    agent any

    environment {
        IMAGE_NAME = 'affiliatelink'
        // Utilisateur et IP publique de l'instance de l'application
        APP_SERVER = 'ubuntu@IP_INSTANCE_APP'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw -B clean test'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Build') {
            steps {
                sh './mvnw -B package -DskipTests'
            }
        }

        stage('Docker build & push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DOCKER_USER',
                                                  passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker build -t "$DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER" -t "$DOCKER_USER/$IMAGE_NAME:latest" .
                        docker push "$DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER"
                        docker push "$DOCKER_USER/$IMAGE_NAME:latest"
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'app-server-ssh', keyFileVariable: 'SSH_KEY')]) {
                    sh '''
                        SSH_OPTS="-i $SSH_KEY -o StrictHostKeyChecking=no"
                        ssh $SSH_OPTS "$APP_SERVER" "mkdir -p ~/affiliatelink"
                        scp $SSH_OPTS deploy/compose.yaml "$APP_SERVER:~/affiliatelink/compose.yaml"
                        ssh $SSH_OPTS "$APP_SERVER" "cd ~/affiliatelink && docker compose pull app && docker compose up -d"
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
