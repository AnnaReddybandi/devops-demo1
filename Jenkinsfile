pipeline {
    agent any
    environment {
        DOCKERHUB = "yourdockerhubusername"   // <-- replace
        IMAGE = "devops-demo"
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t ${DOCKERHUB}/${IMAGE}:$BUILD_NUMBER ."
                }
            }
        }
        stage('Push Image') {
            steps {
                withCredentials([string(credentialsId: 'dockerhub-token', variable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKERHUB --password-stdin'
                    sh "docker push ${DOCKERHUB}/${IMAGE}:$BUILD_NUMBER"
                    sh "docker tag ${DOCKERHUB}/${IMAGE}:$BUILD_NUMBER ${DOCKERHUB}/${IMAGE}:latest"
                    sh "docker push ${DOCKERHUB}/${IMAGE}:latest"
                }
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                // Assumes kubeconfig is available on the Jenkins agent or configured via plugin
                sh "kubectl set image deployment/devops-demo devops-demo=${DOCKERHUB}/${IMAGE}:latest --record || kubectl apply -f k8s/deployment.yaml"
                sh "kubectl apply -f k8s/service.yaml"
            }
        }
    }
    post {
        always {
            cleanWs()
        }
    }
}
