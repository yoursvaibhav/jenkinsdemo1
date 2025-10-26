pipeline {
    agent any
    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }
        stage('Extract Data') {
            steps {
                bat "C:\\Users\\Vaibhav\\AppData\\Local\\Programs\\Python\\Python313\\python.exe extract.py"
            }
        }
    }
}
