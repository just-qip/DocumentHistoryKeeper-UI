def jenkinsBaseUrl = env.JENKINS_URL
def jobName        = env.JOB_NAME
def buildNumber    = env.BUILD_NUMBER
def buildUrl       = "${jenkinsBaseUrl}job/${jobName}/${buildNumber}/"

pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '15'))
    }

    environment {
        APP_NAME     = 'document-history-keeper-ui'
        DEPLOY_DIR   = '/var/www/dockeeper-ui'
        BUILD_OUTPUT = 'dist'
    }

    stages {
        stage('Prepare') {
            steps {
                sh 'node --version'
                sh 'npm --version'
                echo "Build URL: ${buildUrl}"
            }
        }

        stage('Install deps') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Build') {
            steps {
                sh "npm run build -- --output-path=${env.BUILD_OUTPUT}"
            }
        }

        stage('Deploy to /var/www') {
            steps {
                script {
                    // Angular 17+ кладёт index.html в dist/<project>/browser,
                    // старые версии — прямо в dist. Определяем автоматически.
                    def sourceDir = sh(
                        returnStdout: true,
                        script: "ls -d ${env.BUILD_OUTPUT}/*/browser 2>/dev/null | head -1 | tr -d '\\n'"
                    ).trim()
                    if (!sourceDir) {
                        sourceDir = env.BUILD_OUTPUT
                    }
                    echo "Deploying from: ${sourceDir} -> ${env.DEPLOY_DIR}"

                    sh """
                        test -d '${env.DEPLOY_DIR}'
                        rsync -a --delete --delay-updates '${sourceDir}/' '${env.DEPLOY_DIR}/'
                    """
                }
            }
        }
    }

    post {
        success {
            echo "UI deployed: ${env.DEPLOY_DIR}"
        }
        failure {
            echo 'Build or deploy failed — see logs above'
        }
    }
}
