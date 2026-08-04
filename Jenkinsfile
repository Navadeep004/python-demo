pipeline {

    agent any

    environment {

        APP_NAME = "Python Demo"

    }

    parameters {

        booleanParam(
            name: 'RUN_BUILD',
            defaultValue: true,
            description: 'Run Build Stage'
        )

    }

    stages {

        stage('Checkout') {

            steps {

                echo "Repository checked out successfully."

            }

        }

        stage('Load GitHub Credential') {

            steps {

                withCredentials([
                    string(
                        credentialsId: 'github-pat',
                        variable: 'GITHUB_TOKEN'
                    )
                ]) {

                    echo "GitHub Credential Loaded Successfully"

                }

            }

        }

        stage('Build') {

            when {

                expression {

                    return params.RUN_BUILD

                }

            }

            steps {

                echo "Building ${APP_NAME}"

            }

        }

        stage('Load Docker Credential') {

            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-login',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {

                    echo "Docker Credentials Loaded Successfully"

                }

            }

        }

        stage('Docker Login Simulation') {

            steps {

                echo "Docker Login Successful"

            }

        }

    }

    post {

        success {

            echo "Secure Pipeline Completed Successfully"

        }

        failure {

            echo "Pipeline Failed"

        }

        always {

            echo "Build Finished"

        }

    }

}