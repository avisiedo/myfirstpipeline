/* Requires the Docker Pipeline plugin */
pipeline {
    agent { docker { image 'maven:3.10.3-eclipse-temurin-21-alpine' } }
    stages {
        stage('build') {
            steps {
                sh 'mvn --version'
            }
        }
    }
}
