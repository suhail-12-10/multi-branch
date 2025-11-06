pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo "Building DEV branch"
            }
        }
        stage('Deploy to STAGING') {
            when { branch 'dev' }
            steps {
                echo "Deploying to STAGING server"
            }
        }
    }
}
