pipeline {

    agent any

    environment {

        APP_NAME = "Python Demo"

        COMPANY = "Learning Jenkins"

    }

    stages {

        stage('Checkout Verification') {

            steps {

                echo "Checking repository..."

                sh "pwd"

                sh "ls -la"

            }

        }

        stage('Display Application') {

            steps {

                echo "Application: ${APP_NAME}"

                echo "Company: ${COMPANY}"

                sh "cat app.py"

            }

        }

    }

    post {

        success {

            echo "Pipeline completed successfully."

        }

        failure {

            echo "Pipeline failed."

        }

        always {

            echo "Cleaning up..."

        }

    }

}