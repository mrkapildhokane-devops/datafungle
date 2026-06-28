pipeline {
    agent any

    stages {
        stage('Git Clone') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/mrkapildhokane-devops/datafungle.git'
            }
        }

        stage('Build Docker') {
            steps {
                sh 'docker build -t datafungle .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker rm -f datafungle || true
                docker run -d --name datafungle -p 5000:5000 datafungle
                '''
            }
        }
    }
}
