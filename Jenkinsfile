
pipeline {
    agent any

    environment {
        APP_NAME = ''
    }

    stages {

        stage('Checkout Git Repository') {
            steps {
                checkout scm
                echo 'Git repository checked out successfully'
            }
        }

        stage('Identify Splunk App') {
            steps {
                script {
                    def appConf = sh(
                        script: "find . -mindepth 3 -maxdepth 3 -path './*/local/app.conf'",
                        returnStdout: true
                    ).trim()

                    if (!appConf) {
                        error 'No Splunk app found'
                    }

                    env.APP_NAME = appConf.split('/')[1]

                    echo "Identified Splunk App: ${env.APP_NAME}"
                }
            }
        }

        stage('Validate Splunk App') {
            steps {
                sh '''
                    test -f "${APP_NAME}/local/app.conf"
                    test -f "${APP_NAME}/local/inputs.conf"

                    echo "app.conf exists"
                    echo "inputs.conf exists"
                    echo "Splunk app validation successful"
                '''
            }
        }

        stage('Display App Contents') {
            steps {
                sh '''
                    echo "App directory structure:"
                    ls -R "${APP_NAME}"

                    echo "Inputs configuration:"
                    cat "${APP_NAME}/local/inputs.conf"
                '''
            }
        }
    }

    post {
        success {
            echo 'Splunk CI pipeline completed successfully'
        }

        failure {
            echo 'Splunk CI pipeline failed'
        }
    }
}
