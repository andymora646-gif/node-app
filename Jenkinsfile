groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                // For a node-app, this is usually:
                // sh 'npm install'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }
        stage('Artifact') {
            steps {
                echo 'Generating artifact...'
                // This creates a dummy file for your homework requirement
                sh 'echo "This is my artifact" > app.jar'
                archiveArtifacts artifacts: 'app.jar', fingerprint: true
            }
        }
    }
}
