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
                sh 'docker build -t balachandra9267/bala-todo-app:v2 .'
            }
        }

        stage('Test') {
            steps {
                sh 'docker run --rm balachandra9267/bala-todo-app:v2 python manage.py check'
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push balachandra9267/bala-todo-app:v2
                        docker logout
                    '''
                }
            }
        }

        stage('Kubernetes Deploy') {
            steps {
                withCredentials([file(
                    credentialsId: 'kubeconfig-minikube',
                    variable: 'KCFG'
                )]) {
                    sh '''
                        export KUBECONFIG="$KCFG"
                        kubectl set image deployment/bala-todo-app bala-todo-container=balachandra9267/bala-todo-app:v2
                        kubectl rollout status deployment/bala-todo-app --timeout=180s
                        kubectl get pods -l app=bala-todo-app
                    '''
                }
            }
        }
    }
}
