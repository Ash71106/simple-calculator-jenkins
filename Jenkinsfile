pipeline {
    agent any

    tools {
        maven 'Maven-3.10'
        jdk 'JDK 25'
    }

    stages {
        stage('Notify Pipeline Start') {
            steps {
                slackSend(
                    channel: '#experiment-number-10',
                    color: '#439FE0',
                    message: "*STARTED*: `${env.JOB_NAME}` build #${env.BUILD_NUMBER} (<${env.BUILD_URL}|Open Build>)"
                )
            }
        }

        stage('SCM Synchronization') {
            steps {
                echo '📥 Pulling latest code changes from Git repository...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo '🔍 Checking Maven project layout rules...'
                sh 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo '⚙️ Compiling class layers and verifying test logic stability...'
                sh 'mvn clean package'
            }
            post {
                always {
                    echo '📊 Publishing Unit Test trends to Jenkins Dashboard...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo '🔎 Checking SonarQube server...'
                script {
                    def sonarUp = sh(
                        script: 'curl -sf http://localhost:9000/api/system/status | grep -q \'"status":"UP"\'',
                        returnStatus: true
                    ) == 0
                    if (sonarUp) {
                        echo '🔎 Starting SonarQube analysis...'
                        withSonarQubeEnv('SonarQube-Local') {
                            sh 'mvn sonar:sonar'
                        }
                    } else {
                        echo '⚠️ SonarQube is not running on localhost:9000; skipping SonarQube analysis.'
                    }
                }
            }
        }

        stage('Docker Image Build') {
            steps {
                echo 'Building Docker Image...'
                sh '''
                    export PATH="$PATH:/Applications/Docker.app/Contents/Resources/bin:/usr/local/bin:$HOME/.docker/bin:/opt/homebrew/bin"
                    docker build -t simple-calculator:${BUILD_NUMBER} .
                    docker tag simple-calculator:${BUILD_NUMBER} simple-calculator:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed flawlessly! Code stability confirmed.'
            slackSend(
                channel: '#experiment-number-10',
                color: 'good',
                message: "*SUCCESS*: `${env.JOB_NAME}` build #${env.BUILD_NUMBER} passed (<${env.BUILD_URL}|Open Build>)"
            )
        }
        failure {
            echo 'CI Pipeline broken. Check console logs for build failures or breaking test regressions.'
            slackSend(
                channel: '#experiment-number-10',
                color: 'danger',
                message: "*FAILURE*: `${env.JOB_NAME}` build #${env.BUILD_NUMBER} failed (<${env.BUILD_URL}console|Console Output>)"
            )
        }
        unstable {
            slackSend(
                channel: '#experiment-number-10',
                color: 'warning',
                message: "*UNSTABLE*: `${env.JOB_NAME}` build #${env.BUILD_NUMBER} has test/quality issues (<${env.BUILD_URL}|Open Build>)"
            )
        }
        aborted {
            slackSend(
                channel: '#experiment-number-10',
                color: '#808080',
                message: "⏹️ *ABORTED*: `${env.JOB_NAME}` build #${env.BUILD_NUMBER} was aborted (<${env.BUILD_URL}|Open Build>)"
            )
        }
    }
}
