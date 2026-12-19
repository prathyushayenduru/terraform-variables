pipeline {
    agent any
    /*environment {
        TF_VAR_filename = 'environment.txt'
        TF_VAR_content  = 'Values from environment variables'
    }*/
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/prathyushayenduru/terraform-variables.git'
            }
        }
      /*stage('Inject Variables') {
            steps {
                writeFile file: 'terraform.tfvars.json',
                          text: '''
{
    "filename": "json.txt",
    "content": "Values from JSON file"
}
'''
            }
      }*/
        stage('Init') {
            steps {
                sh 'terraform init'
            }
        }

        stage('Plan') {
            steps {
                 sh 'terraform plan -input=false -var-file=custom.tfvars -out=tfplan'

                /*sh '''
                    terraform plan -input=false \
                    -var="filename=cli.txt" \
                    -var="content=Values from CLI arguments" \
                    -out=tfplan
                '''*/
            }
        }

        stage('Apply') {
            steps {
                sh 'terraform apply tfplan'
            }
        }

        stage('Print') {
            steps {
                sh 'cat custom.txt'
            }
        }
 }   
}
