pipeline {
    agent any
    stages {
        stage('download source code') {
            steps {
                git(
                    url: 'https://github.com/sanni-githu/sanni_repo.git',
                    branch: 'main',
                    credentialsId: 'githubcred'
                )
            }
        }
        stage('listing the data') {
            steps {
                sh 'ls -a'
            }
        }
        stage('docker container data') {
            steps {
                sh """
                    rsync -av --delete --exclude=.git --exclude=Jenkinsfile --rsync-path="sudo rsync" ./ root@192.168.56.131:/var/lib/docker/volumes/apachevol/_data
                """
            }
        }
        stage('verify deployment') {
            steps {
                sh """
                    curl -f http://192.168.56.131:80
                """
            }
        }
    }
}
