pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Compiling the application...'
                sh 'echo "This is the build step" > build.txt'
            }
        }
        stage('Test') {
            steps {
                echo 'Running unit tests...'
                sh 'ls -la'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying to staging...'
            }
        }
    }
}
