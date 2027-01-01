
pipeline {
    agent any

environment {
    SPLUNK_APP_DIR = ''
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
            def appDir = sh(
                script: '''
                    for app_dir in */; do
                        if [ -f "${app_dir}local/app.conf" ]; then
                            echo "${app_dir%/}"
                            break
                        fi
                    done
                ''',
                returnStdout: true
            ).trim()

            echo "Detected directory from Linux: [${appDir}]"

            if (appDir.isEmpty()) {
                error 'No Splunk app found'
            }

            env.SPLUNK_APP_DIR = appDir

            echo "Jenkins environment variable: [${env.SPLUNK_APP_DIR}]"
        }
    }
}
       stage('Validate Splunk App') {
    steps {
        sh '''
            echo "Validating app: ${SPLUNK_APP_DIR}"

            test -f "${SPLUNK_APP_DIR}/local/app.conf"
            test -f "${SPLUNK_APP_DIR}/local/inputs.conf"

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
