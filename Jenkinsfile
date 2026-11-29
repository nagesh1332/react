

pipeline {
    agent {
        label 'ec2-linux'
    }
    

    stages {
        
        stage('Client CI') {
            steps {
                dir('client') {
                    sh 'npm ci'
                    sh 'npm run lint'
                    sh 'npm run build'
                }
            }
        }

        stage('Server CI') {
            steps {
                dir('server') {
                    sh 'npm ci'
                    sh 'node --check main.js'
                    sh 'node --check utils/db.js'
                }
            }
        }
    }
}
