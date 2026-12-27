pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code source récupéré depuis GitHub'
                sh 'ls -la'
            }
        }
        stage('Vérification Docker') {
            steps {
                sh 'docker --version'
                sh 'docker compose version'
            }
        }
        stage('Build & Start Docker Compose') {
            steps {
                sh 'docker compose down || true'
                sh 'docker compose up -d --build'
            }
        }
        stage('Vérification des conteneurs') {
            steps {
                sh 'docker ps'
            }
        }
    }
}
