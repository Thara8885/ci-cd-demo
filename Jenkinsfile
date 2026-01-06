pipeline {
    agent any

    environment {
        AWS_REGION =  'us-east-1'
        ACCOUNT_ID = '321209673437'
        ECR_REPO = 'python-web-app'
        IMAGE_TAG = 'latest'
    }

    stages {
        stage("Get the code"){
            steps{
                 checkout scm
            }
        }

        stage('Verify Environment'){
            steps{
                sh '''
                 echo "Docker version:"
                 docker --version
                 echo "aws cli version:"
                 aws --version
                 '''
            }
        }

        stage("Build docker image"){
            steps{
                sh 'docker build -t $ECR_REPO:$IMAGE_TAG . '
            }
        }

        stage("Login to ECR"){
            steps{
                sh '''
                  aws ecr get-login-password --region $AWS_REGION | \
                  docker login --username AWS --password-stdin \
                  $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

                  '''
            }
        }

        stage('Tag the image'){
            steps{
                sh '''
                  docker tag $ECR_REPO:$IMAGE_TAG 
                  $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPO:$IMAGE_TAG
                  '''
            }
        }

        stage('Push the image'){
            steps{
                sh '''
                  docker push $ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPO:$IMAGE_TAG
                  '''
            }
        }

    }
}