pipeline {
    agent any

    triggers {
        cron('H/2 * * * *')
    }

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/rayenkhediri/DevOps-AppGestionDesProjets.git'
            }
        }
        stage('Compile') {
            steps {
                dir('backend') {
                    sh 'mvn compile'
                }
            }
        }
    }
}
