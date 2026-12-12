pipeline {
    agent any

    tools {
        // JDK skonfigurowane w Jenkinsie (Manage Jenkins -> Tools) pod nazwą "Java 21"
        jdk 'Java 21'
    }

    environment {
        // Lokalizacja JDK, używana w kolejnych krokach
        JAVA_HOME = tool 'Java 21'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/notaliep/app-java.git'
            }
        }
        stage('Compile') {
            steps {
                bat '''
                    if not exist build\\classes mkdir build\\classes
                    "%JAVA_HOME%\\bin\\javac" -d build\\classes Main.java
                '''
            }
        }
        stage('Prepare Manifest') {
            steps {
                bat 'echo Main-Class: Main> build\\classes\\MANIFEST.MF'
            }
        }
        stage('Package') {
            steps {
                bat '''
                    if not exist build\\jar mkdir build\\jar
                    "%JAVA_HOME%\\bin\\jar" cfm build\\jar\\MyApplication.jar build\\classes\\MANIFEST.MF -C build\\classes .
                '''
            }
        }
        stage('Run') {
            steps {
                bat '"%JAVA_HOME%\\bin\\java" -jar build\\jar\\MyApplication.jar'
            }
        }
    }
}
