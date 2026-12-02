pipeline {
    agent any

    stages {
        stage('Prepare environment') {
            steps {
                echo 'Preparing Docker and checking out application sources'
                dir('ansible-lr4') {
                    sh 'ansible-playbook firstPlaybook.yml --tags deploy'
                }
            }
        }

        stage('Start applications') {
            steps {
                echo 'Building and starting microservices'
                dir('ansible-lr4') {
                    sh 'ansible-playbook firstPlaybook.yml --tags start'
                }
            }
        }
    }
}