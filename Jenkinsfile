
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

        stage('Docker Build') {
            steps {
                bat 'docker build -t 4vv24ci149/secondia:latest .'
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials12',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    bat 'docker logout'
                    bat 'echo %DOCKERHUB_TOKEN% | docker login -u %DOCKERHUB_USER% --password-stdin'
                    bat 'docker push 4vv24ci149/secondia:latest'
                    bat 'docker logout'
                }
            }
        }
    }

    post {
        success {
            echo 'Maven build, SonarQube analysis and Docker Hub push completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output for errors.'
        }
    }
}
