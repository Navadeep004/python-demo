pipeline {

    agent any

    stages {

        stage('Checkout Verification') {

            steps {

                echo "Repository downloaded successfully."

                sh "pwd"

                sh "ls -la"

            }

        }

        stage('Display Python File') {

            steps {

                echo "Displaying app.py"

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

            echo "Build Finished."

        }

    }

}