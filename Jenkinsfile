pipeline {
    agent any
    options {
        timeout(time: 1800, unit: 'SECONDS')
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
    }
}
