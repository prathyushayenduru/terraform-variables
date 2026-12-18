pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/prathyushayenduru/terraform-variables.git'
            }
        }

        stage('Init') {
            steps {
                sh 'terraform init'
            }
        }

        stage('Plan') {
            steps {
                sh 'terraform plan -input=false -out=tfplan'
            }
        }

        stage('Apply') {
            steps {
                sh 'terraform apply tfplan'
            }
        }

        stage('Print') {
            steps {
                sh 'cat default.txt'
            }
        }
 }   
}
