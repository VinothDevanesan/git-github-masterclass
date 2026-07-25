pipeline {
    agent any
      environment{
        APP_NAME = "BankApp"
        VERSION = "1.0"
      }
    stages {
        stage('Build') {
            steps {
                echo "Building ${APP_NAME}"    
                echo "Version: ${VERSION}"
                echo 'Packaging Application...'
            }
        }
    }
}