pipeline {
    agent any
    options {
        timeout(time: 1800, unit: 'SECONDS')
    }
    environment {
        IMAGE_NAME = 'myfirstpipeline'
        TAG = 'latest'
        DOCKER_LOGIN = 'avisiedo'
        DOCKER_PWD = credentials('docker-pwd')
    }
    stages {
        stage('Install dependencies') {
            steps {
                sh '''
                python3 -m venv .venv
                . .venv/bin/activate
                pip install -U pip
                pip install -r requirements.txt
                '''
            }
        }
        stage('Run linter') {
            steps {
                sh '''
                . .venv/bin/activate
                flake8 --exclude=.venv* --statistics
                '''
            }
        }
        stage('Run unit tests') {
            steps {
                sh '''
                . .venv/bin/activate
                pytest -v
                '''
            }
        }
        stage('Build and Push docker') {
            steps {
                sh '''
                . .venv/bin/activate
                docker build -t docker.io/avisiedo/$IMAGE_NAME:$TAG .
                echo $DOCKER_PWD | docker login -u $DOCKER_LOGIN --password-stdin
                docker push docker.io/avisiedo/$IMAGE_NAME:$TAG
                '''
            }
        }
    }
}
