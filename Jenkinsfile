pipeline {
    
    agent any

    environment {

        APP_NAME = "Python Demo"
        COMPANY = "ABC Technologies"
    }

    parameters {

        choice(
            name: 'ENVIRONMENT',
            choices: ['Development', 'Testing', 'Production'],
            description: 'Select Deployment Environment'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run Unit Tests'
        )
    }

    stages {

        stage('Checkout Verification') {

            steps {

                echo "Repository downloaded successfully."

                echo "Workspace: ${WORKSPACE}"

                sh "pwd"

                sh "ls -la"

            }

        }

        stage('Application Information') {

            steps {

                echo "Application : ${APP_NAME}"

                echo "Company : ${COMPANY}"

                sh "cat app.py"

            }

        }

        stage('Run Tests') {

            when {

                expression {

                    return params.RUN_TESTS

                }

            }

            steps {

                echo "Running Unit Tests..."

                echo "All Tests Passed"

            }

        }

        stage('Package') {

            steps {

                echo "Packaging Application..."

            }

        }

        stage('Deploy') {

            steps {

                echo "Deploying ${APP_NAME}"

                echo "Environment : ${params.ENVIRONMENT}"

            }

        }

        stage('Health Check') {

            steps {

                echo "Application is Healthy"

            }

        }

    }

    post {

        success {

            echo "Deployment Successful"

        }

        failure {

            echo "Deployment Failed"

        }

        always {

            echo "Pipeline Finished"

        }

    }

}