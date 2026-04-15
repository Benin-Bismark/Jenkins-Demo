pipeline {

    agent { label 'java-build-agent' }

    environment {
        APP_NAME           = 'Jenkins-Demo'
        SONAR_HOST_URL     = 'http://localhost:9000'
        SONAR_TOKEN        = credentials('sonarqube-token')
        TEAMS_WEBHOOK      = credentials('teams-webhook-url')
        NOTIFICATION_EMAIL = credentials('notification-email')
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Compiling Java source code...'
                bat 'mvn clean compile -B'
            }
        }

        stage('Unit Tests') {
            steps {
                echo 'Running JUnit tests...'
                bat 'mvn test -B'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Code Quality - SonarQube') {
            steps {
                echo 'Running SonarQube analysis...'
                bat "mvn sonar:sonar -Dsonar.projectKey=%APP_NAME% -Dsonar.host.url=%SONAR_HOST_URL% -Dsonar.login=%SONAR_TOKEN% -B"
            }
            post {
                success {
                    echo 'SonarQube analysis complete! View at http://localhost:9000'
                }
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging into JAR...'
                bat 'mvn package -DskipTests -B'
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/*.jar',
                                     fingerprint: true
                }
            }
        }

        stage('Deploy to Staging') {
            when {
                branch 'master'
            }
            steps {
                echo "Deploying ${APP_NAME} to staging server..."
                echo 'Staging deployment complete!'
            }
        }

    }

    post {

        always {
            echo "Pipeline finished. Status: ${currentBuild.currentResult}"
            echo "Duration: ${currentBuild.durationString}"
        }

        success {
            echo "BUILD PASSED - ${env.JOB_NAME} #${env.BUILD_NUMBER}"
            slackSend(
                color: 'good',
                message: """
                    *BUILD PASSED* :white_check_mark:
                    *Job:* ${env.JOB_NAME}
                    *Build:* #${env.BUILD_NUMBER}
                    *Duration:* ${currentBuild.durationString}
                    *Console:* ${env.BUILD_URL}console
                """.stripIndent()
            )
        }

        failure {
            echo "BUILD FAILED - ${env.JOB_NAME} #${env.BUILD_NUMBER}"
            slackSend(
                color: 'danger',
                message: """
                    *BUILD FAILED* :x:
                    *Job:* ${env.JOB_NAME}
                    *Build:* #${env.BUILD_NUMBER}
                    *Duration:* ${currentBuild.durationString}
                    *Console:* ${env.BUILD_URL}console
                """.stripIndent()
            )
            office365ConnectorSend(
                webhookUrl: "${env.TEAMS_WEBHOOK}",
                status: 'FAILED',
                color: '#FF0000',
                message: "Build **#${env.BUILD_NUMBER}** of **${env.JOB_NAME}** FAILED. [View Console](${env.BUILD_URL}console)"
            )
            emailext(
                subject: "BUILD FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                to: "${env.NOTIFICATION_EMAIL}",
                mimeType: 'text/html',
                body: """
                    <h2 style="color:red;">Build Failed</h2>
                    <table>
                        <tr><td><b>Job:</b></td><td>${env.JOB_NAME}</td></tr>
                        <tr><td><b>Build:</b></td><td>#${env.BUILD_NUMBER}</td></tr>
                        <tr><td><b>Duration:</b></td><td>${currentBuild.durationString}</td></tr>
                        <tr><td><b>Console:</b></td><td><a href="${env.BUILD_URL}console">Click here</a></td></tr>
                    </table>
                    <h3>Last 50 lines of build log:</h3>
                    <pre>${currentBuild.rawBuild.getLog(50).join('\n')}</pre>
                """
            )
        }

        unstable {
            echo "BUILD UNSTABLE - some tests failed"
            slackSend(
                color: 'warning',
                message: """
                    *BUILD UNSTABLE* :warning:
                    *Job:* ${env.JOB_NAME}
                    *Build:* #${env.BUILD_NUMBER}
                    Some tests failed. Check: ${env.BUILD_URL}testReport
                """.stripIndent()
            )
        }

    }

}