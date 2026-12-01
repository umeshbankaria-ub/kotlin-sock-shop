pipeline {
    agent any

    environment {
        IMAGE_REPO = "ghcr.io/umeshbankaria-ub/kotlin-sock-shop"
        IMAGE_TAG  = "\${env.BUILD_NUMBER}"
    }

    stages {
        stage('Build Application') {
            steps {
                sh 'chmod +x gradlew && ./gradlew clean assemble'
            }
        }

        stage('Unit Tests (UT)') {
            steps {
                sh './gradlew test'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'build/test-results/test/*.xml'
                }
            }
        }

        stage('Build & Push Docker Image') {
            when {
                branch 'master'
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-pat', usernameVariable: 'GH_USER', passwordVariable: 'GH_TOKEN')]) {
                    sh '''
                        echo "\$GH_TOKEN" | docker login ghcr.io -u "\$GH_USER" --password-stdin
                        docker build -t \${IMAGE_REPO}:\({IMAGE_TAG} -t\){IMAGE_REPO}:latest .
                        docker push \({IMAGE_REPO}:\){IMAGE_TAG}
                        docker push \${IMAGE_REPO}:latest
                    '''
                }
            }
        }

        stage('Deploy to Dev (k3s)') {
            when {
                branch 'master'
            }
            steps {
                sh '''
                    sed "s|IMAGE_TAG|\${IMAGE_TAG}|g" k8s/dev/deployment.yaml | sudo /usr/local/bin/k3s kubectl apply -f -
                    sudo /usr/local/bin/k3s kubectl rollout status deployment/kotlin-sock-shop -n sock-shop-dev --timeout=120s
                '''
            }
        }

        stage('Approve Production Deployment') {
            when {
                branch 'master'
            }
            steps {
                input message: "Deploy \({IMAGE_REPO}:\){IMAGE_TAG} to Production?", ok: "Deploy to Prod"
            }
        }

        stage('Deploy to Prod (k3s)') {
            when {
                branch 'master'
            }
            steps {
                sh '''
                    sed "s|IMAGE_TAG|\${IMAGE_TAG}|g" k8s/prod/deployment.yaml | sudo /usr/local/bin/k3s kubectl apply -f -
                    sudo /usr/local/bin/k3s kubectl rollout status deployment/kotlin-sock-shop -n sock-shop-prod --timeout=120s
                '''
            }
        }
    }
}
