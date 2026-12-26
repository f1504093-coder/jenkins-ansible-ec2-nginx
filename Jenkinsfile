pipeline {
    agent any
        triggers { pollSCM('H/2 * * * *') }
    stages {
        stage('Syntax Check') {
            steps { sh 'ansible-playbook --syntax-check playbook.yml' }
        }
        stage('Deploy') {
            steps { sh 'ansible-playbook playbook.yml' }
        }
    }
}
