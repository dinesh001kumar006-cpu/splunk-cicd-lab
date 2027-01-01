
import groovy.transform.Field

@Field String splunkAppDir = ''

pipeline {
    agent any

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
                    splunkAppDir = sh(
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

                    if (!splunkAppDir) {
                        error 'No Splunk app found'
                    }

                    echo "Detected Splunk App: ${splunkAppDir}"
                }
            }
        }

        stage('Validate Splunk App') {
            steps {
                script {
                    sh """
                        echo "Validating app: ${splunkAppDir}"

                        test -f "${splunkAppDir}/local/app.conf"
                        test -f "${splunkAppDir}/local/inputs.conf"

                        echo "app.conf exists"
                        echo "inputs.conf exists"
                        echo "Splunk app validation successful"
                    """
                }
            }
        }

        stage('Display App Contents') {
            steps {
                script {
                    sh """
                        echo "App directory structure:"
                        ls -R "${splunkAppDir}"

                        echo "Inputs configuration:"
                        cat "${splunkAppDir}/local/inputs.conf"
                    """
                }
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
