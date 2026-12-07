
pipeline {
    agent any

    tools {
        // Nazwy narzędzi z Manage Jenkins -> Tools
        jdk 'Java'
        maven 'Maven'
    }

    environment {
        JAVA_HOME  = tool 'Java'
        MAVEN_HOME = tool 'Maven'
        PATH       = "${MAVEN_HOME}\\bin;${JAVA_HOME}\\bin;${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/spring-projects/spring-petclinic.git', branch: 'main'
            }
        }

        stage('Tools check') {
            steps {
                bat 'java -version'
                bat 'mvn -v'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn -B clean package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                bat '.\\mvnw.cmd test'
            }
            post {
                always {
                    // Publikuje raport z wynikami testu JUnit
                    junit 'target\\surefire-reports\\*.xml'
                }
            }
        }
