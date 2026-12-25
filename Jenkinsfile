pipeline {
    agent any
    stages { 
        stage('Build Image') { 
            steps {
                sh 'docker build -t headphone:${BUILD_NUMBER} .'
            }
        }
    }
}
