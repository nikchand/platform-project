pipeline {
    agent any

    stages {
        stage('Check Tools') {
            steps {
                sh 'kubectl version --client'
                sh 'helm version'
            }
        }

        stage('Create Namespaces') {
            steps {
                sh 'kubectl apply -f manifests/namespaces.yaml'
            }
        }

        stage('Add Helm Repo') {
            steps {
                sh 'helm repo add bitnami https://charts.bitnami.com/bitnami || true'
                sh 'helm repo update'
            }
        }

        stage('Deploy NGINX') {
            steps {
                sh '''
                helm upgrade --install nginx-app bitnami/nginx \
                  -n nginx-app \
                  -f envs/dev/values-nginx.yaml \
                  --create-namespace
                '''
            }
        }

        stage('Deploy Redis') {
            steps {
                sh '''
                helm upgrade --install redis bitnami/redis \
                  -n redis \
                  -f envs/dev/values-redis.yaml \
                  --create-namespace
                '''
            }
        }

        stage('Verify') {
            steps {
                sh 'kubectl get ns'
                sh 'kubectl get pods -n nginx-app'
                sh 'kubectl get pods -n redis'
                sh 'helm list -A'
            }
        }
    }
}
