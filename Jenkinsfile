pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build and Test') {
            steps {
                bat 'mvn clean verify'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.2.0.4988:sonar -Dsonar.projectKey=SecondIA'
                }
            }
        }
    }

    post {
        success {
            echo 'Build and SonarQube analysis successful!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
