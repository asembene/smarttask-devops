pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')
        DOCKERHUB_USER = "${DOCKERHUB_CREDENTIALS_USR}"
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Récupération du code depuis GitHub...'
                checkout scm
            }
        }

        stage('Build Backend Image') {
            steps {
                echo 'Construction de l\'image backend...'
                sh "docker build -t ${DOCKERHUB_USER}/smarttask-backend:${IMAGE_TAG} -t ${DOCKERHUB_USER}/smarttask-backend:latest ./backend"
            }
        }

        stage('Build Frontend Image') {
            steps {
                echo 'Construction de l\'image frontend...'
                sh "docker build -t ${DOCKERHUB_USER}/smarttask-frontend:${IMAGE_TAG} -t ${DOCKERHUB_USER}/smarttask-frontend:latest ./frontend"
            }
        }

        stage('Login to Docker Hub') {
            steps {
                echo 'Connexion au registre Docker Hub...'
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
            }
        }

        stage('Push Images') {
            steps {
                echo 'Publication des images sur Docker Hub...'
                sh "docker push ${DOCKERHUB_USER}/smarttask-backend:${IMAGE_TAG}"
                sh "docker push ${DOCKERHUB_USER}/smarttask-backend:latest"
                sh "docker push ${DOCKERHUB_USER}/smarttask-frontend:${IMAGE_TAG}"
                sh "docker push ${DOCKERHUB_USER}/smarttask-frontend:latest"
            }
        }
    }

    post {
        success {
            echo 'Pipeline exécuté avec succès !'
        }
        failure {
            echo 'Le pipeline a échoué. Consultez les logs ci-dessus.'
        }
        always {
            sh 'docker logout'
        }
    }
}
