pipeline {
    agent any

    stages {
        stage('Build Image') {
            steps {
                bat 'docker build -t qa-pipeline-practice .'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'docker run --rm qa-pipeline-practice > test-output.txt 2>&1'
            }

            post {
                always {
                    archiveArtifacts artifacts: 'test-output.txt'
                }
            }
        }
    }
}