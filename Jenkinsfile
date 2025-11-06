pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo "Building MAIN branch"
            }
        }
        stage('Deploy to PROD') {
            when { branch 'main' }
            steps {
                echo "Deploying to PROD server"
            }
        }
    }
}
