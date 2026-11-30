pipeline {
    agent any
    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '773135747657'
        ECR_REPO = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/project4-app"
        IMAGE_TAG = "v${BUILD_NUMBER}"
        GITOPS_REPO = "github.com/<YOUR_GITHUB_USER>/project4-gitops.git"
    }
    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }
        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${ECR_REPO}:${IMAGE_TAG} ."
            }
        }
        stage('Trivy Image Scan') {
            steps {
                sh "trivy image --severity HIGH,CRITICAL --exit-code 0 ${ECR_REPO}:${IMAGE_TAG}"
            }
        }
        stage('Push Image to ECR') {
            steps {
                sh """
                aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com
                docker push ${ECR_REPO}:${IMAGE_TAG}
                """
            }
        }
        stage('Update GitOps Manifest') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-creds', usernameVariable: 'GIT_USER', passwordVariable: 'GIT_PASS')]) {
                    sh """
                    rm -rf project4-gitops
                    git clone https://${GIT_USER}:${GIT_PASS}@${GITOPS_REPO}
                    cd project4-gitops
                    sed -i "s|image: .*|image: ${ECR_REPO}:${IMAGE_TAG}|g" deployment.yaml
                    git config user.email "jenkins@ci.local"
                    git config user.name "Jenkins CI"
                    git add deployment.yaml
                    git commit -m "CI: Update image tag to ${IMAGE_TAG}"
                    git push origin main
                    """
                }
            }
        }
    }
}
