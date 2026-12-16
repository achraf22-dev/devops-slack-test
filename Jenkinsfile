pipeline {
    agent {
        docker {
            image 'my-maven-git:latest'
            args '--entrypoint=""'
        }
    }
    triggers {
        githubPush()
    }
    stages {
        stage('Checkout') {
            steps {
                sh "rm -rf *"
                git branch: 'main', credentialsId: 'github-pat', url: 'https://github.com/achraf22-dev/devops-slack-test.git'
                script {
                    env.COMMIT_MSG = sh(script: "git log -1 --pretty=%B", returnStdout: true).trim()
                    env.COMMIT_AUTHOR = sh(script: "git log -1 --pretty=%an", returnStdout: true).trim()
                    env.COMMIT_HASH = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
                }
            }
        }
        stage('Build') {
            steps {
                sh 'ls -la'
                sh 'echo "Build check passed!"'
            }
        }
    }
    post {
        success {
            slackSend(
                channel: '#all-devops',
                color: 'good',
                message: "*SUCCESS:* `${env.JOB_NAME}` #${env.BUILD_NUMBER} (<${env.BUILD_URL}|Open>)\n*Commit:* `${env.COMMIT_HASH}` — \"${env.COMMIT_MSG}\" by *${env.COMMIT_AUTHOR}*"
            )
        }
        failure {
            slackSend(
                channel: '#all-devops',
                color: 'danger',
                message: "*FAILED:* `${env.JOB_NAME}` #${env.BUILD_NUMBER} (<${env.BUILD_URL}|Open>)\n*Commit:* `${env.COMMIT_HASH}` — \"${env.COMMIT_MSG}\" by *${env.COMMIT_AUTHOR}*"
            )
        }
    }
}
