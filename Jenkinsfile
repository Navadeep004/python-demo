pipeline {

    agent any

    stages {

        stage('Access GitHub Token') {
            steps{
                withCredentials([
                    string (
                        credentialsId: 'github-token',
                        variable: 'TOKEN'
                    )
                ]) {
                    echo "GitHub Token Retrieved Successfully"
                    echo "Token is Securely loaded."
                    sh 'echo "Token Length: ${#TOKEN}"'
                }
            }
            
        }
    }
}