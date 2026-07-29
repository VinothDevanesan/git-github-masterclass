pipeline {
    agent any

    parameters {

        string(
            name: 'VERSION',
            defaultValue: '1.0',
            description: 'Application Version'
        )

        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'qa', 'prod'],
            description: 'Choose deployment environment'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run Unit Tests'
        )
    }

    stages {

        stage('Build') {
            steps {
                echo "Building Version ${params.VERSION}"
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying to ${params.ENVIRONMENT}"
            }
        }

        stage('Testing') {
            steps {
                echo "Run Tests = ${params.RUN_TESTS}"
            }
        }
    }
}