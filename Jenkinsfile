@Library('jenkins-shared') _

pipeline {
    agent any
    environment {
        DOCKER_REPO = "abhishek099/jenkins-shared-mlops-project"
    }
    stages {
        stage('Checkout') {
            steps {
                gitCheckout('https://github.com/abhiagnihotri099/MlOps-Project_Code.git','*/main','github-token')

            }
        }

        stage('Build & Push Image') {
            steps {
                dockerBuildAndPush(DOCKER_REPO,'dockerhub-token')
            }
        }

        stage('Install Kubectl') {
            steps {
               installKubectl()
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                k8sDeploy('kubeconfig')
            }
        }
    }
}
