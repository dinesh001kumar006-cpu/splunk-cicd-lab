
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
    stage('Deploy to Splunk DS') {
    steps {
        script {
            withCredentials([
                sshUserPrivateKey(
                    credentialsId: 'splunk-ds-ssh',
                    keyFileVariable: 'SSH_KEY',
                    usernameVariable: 'SSH_USER'
                )
            ]) {
                sh """
                    set -euo pipefail

                    echo "Deploying ${splunkAppDir} to Splunk DS"

                    tar -czf - "${splunkAppDir}" | ssh \
                        -i "\$SSH_KEY" \
                        -o BatchMode=yes \
                        -o StrictHostKeyChecking=yes \
                        "\$SSH_USER@100.54.95.131" \
                        "mkdir -p /opt/splunk/etc/deployment-apps &&
                         tar -xzf - -C /opt/splunk/etc/deployment-apps &&
                         chown -R splunk:splunk /opt/splunk/etc/deployment-apps/${splunkAppDir} &&
                         /opt/splunk/bin/splunk reload deploy-server"

                    echo "Deployment completed successfully"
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
