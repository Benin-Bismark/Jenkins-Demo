pipeline {

    agent    agent { label 'java-build-agent' }

    // ----------------------------------------------------------
    // SECURE CREDENTIALS & ENVIRONMENT VARIABLES
    // SonarQube token is stored in Jenkins Credentials Manager
    // never hardcoded here. Jenkins injects it at runtime.
    // ----------------------------------------------------------
    environment {
        APP_NAME       = 'Jenkins-Demo'
        SONAR_HOST_URL = 'http://localhost:9000'
        SONAR_TOKEN    = credentials('sonarqube-token')
    }

    options {
        // Fail build if it runs longer than 30 minutes
        timeout(time: 30, unit: 'MINUTES')
        // Add timestamps to every console log line
        timestamps()
    }

    stages {

        // STAGE 1: CHECKOUT
        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                checkout scm
            }
        }

        // STAGE 2: BUILD
        stage('Build') {
            steps {
                echo 'Compiling Java source code...'
                bat 'mvn clean compile -B'
            }
        }

        // STAGE 3: UNIT TESTS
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

        // STAGE 4: SONARQUBE CODE QUALITY
        // Only runs if Unit Tests passed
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

        // STAGE 5: PACKAGE
        // Creates a deployable JAR file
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

        // STAGE 6: DEPLOY TO STAGING
        // Only runs on master branch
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

    // ----------------------------------------------------------
    // NOTIFICATIONS - fires after all stages complete
    // ----------------------------------------------------------
    post {
        success {
            echo "BUILD PASSED - ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
        failure {
            echo "BUILD FAILED - ${env.JOB_NAME} #${env.BUILD_NUMBER}"
            mail to: 'team@example.com',
                 subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Build failed. Check console: ${env.BUILD_URL}"
        }
        unstable {
            echo "BUILD UNSTABLE - some tests failed"
        }
    }
}