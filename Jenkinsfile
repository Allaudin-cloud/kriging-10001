pipeline {
    agent any

    stages {

        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }

        stage('Run Kriging_1.0.0') {
            steps {
                dir('Branches/Kriging_1.0.0') {
                    bat 'dir'
                }
            }
        }

        stage('Run Trunk') {
            steps {
                dir('Trunk') {
                    bat 'dir'
                }
            }
        }
    }

    post {
        always {
            bat '''
            echo Post Actions Stage Running...
            echo.
            dir
            '''
        }
    }
}