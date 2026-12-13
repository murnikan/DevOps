pipeline {
    agent any
    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }
    environment {
        LAB_HOST = '192.168.56.12'
        LAB_USER = 'ubuntu'
    }
    stages {
        stage('Prepare environment') {
            steps {
                git branch: 'fix/lr3', url: 'https://github.com/murnikan/DevOps.git'
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'playbook.yml',
                        inventory: 'inventory/stend1/hosts',
                        credentialsId: 'lab-ubuntu',
                        hostKeyChecking: true,
                        tags: 'deploy'
                    )
                }
            }
        }
        stage('Start applications') {
            steps {
                dir('ansible') {
                    ansiblePlaybook(
                        playbook: 'playbook.yml',
                        inventory: 'inventory/stend1/hosts',
                        credentialsId: 'lab-ubuntu',
                        hostKeyChecking: true,
                        tags: 'start'
                    )
                }
            }
        }
    }
}
