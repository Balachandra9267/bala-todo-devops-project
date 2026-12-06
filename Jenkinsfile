pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'GitHub source code checked out'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Bala Todo Django application'
                sh 'docker build -t balachandra9267/bala-todo-app:v2 .'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Django checks'
                sh 'docker run --rm balachandra9267/bala-todo-app:v2 python manage.py check'
            }
        }
    }
}
