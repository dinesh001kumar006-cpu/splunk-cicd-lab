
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
            def appDirs = sh(
                script: '''
                    for app_dir in */; do
                        if [ -f "${app_dir}local/app.conf" ]; then
                            printf '%s\\n' "${app_dir%/}"
                        fi
                    done
                ''',
                returnStdout: true
            ).trim().readLines()

            if (appDirs.size() == 0) {
                error 'No Splunk app found in repository'
            }

            if (appDirs.size() > 1) {
                error 'Multiple Splunk apps found. Expected only one.'
            }

            env.APP_NAME = appDirs[0]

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
