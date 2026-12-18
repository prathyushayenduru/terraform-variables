pipeline {
    agent any
    environment {
        TF_VAR_filename = 'environment.txt'
        TF_VAR_content  = 'Values from environment variables'
    }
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
                sh 'cat environment.txt'
            }
        }
 }   
}
