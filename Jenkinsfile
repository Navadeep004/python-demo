pipeline {

    agent any

    stages {

        stage('Checkout Verification') {

            steps {

                echo "Pipeline Version 2 - Running from GitHub"

                sh "pwd"

                sh "ls -la"

            }

        }

        stage('Display Python File') {

            steps {

                echo "====Displaying app.py===="

                sh "cat app.py"

                echo "-------------------------"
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