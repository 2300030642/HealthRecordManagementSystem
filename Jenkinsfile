
pipeline {
    agent any

    environment {
        BACKEND_IMAGE = '2300030642/healthrecord-backend'
        FRONTEND_IMAGE = '2300030642/healthrecord-frontend'
    }

    stages {
        stage('Checkout Source Code') {
            steps {
                checkout scm
                echo 'Source code downloaded successfully'
            }
        }

        stage('Build Backend Docker Image') {
            steps {
                sh 'docker build -f backend.Dockerfile -t $BACKEND_IMAGE:v1 HealthRecordBackend'
            }
        }

        stage('Build Frontend Docker Image') {
            steps {
                sh 'docker build -f frontend.Dockerfile -t $FRONTEND_IMAGE:v1 FRONTEND'
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASSWORD" | docker login \
                          -u "$DOCKER_USERNAME" --password-stdin
                    '''
                }
            }
        }

        stage('Push Images to Docker Hub') {
            steps {
                sh 'docker push $BACKEND_IMAGE:v1'
                sh 'docker push $FRONTEND_IMAGE:v1'
            }
        }
    }

    post {
        success {
            echo 'Health Record CI/CD Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }
    }
}
