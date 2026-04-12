pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh './gradlew clean build'
            }
        }

        stage('SonarQube') {
            steps {
                sh './gradlew sonarqube -Dsonar.login=d7be5af2e61239e198603d994052f48548d1eeb7'
            }
        }
    }
}