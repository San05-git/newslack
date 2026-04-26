pipeline{
    agent any
    tools{
        maven 'Maven3'
    }
    stages{
        stage('CHECKOUT'){
            steps{
                git 'https://github.com/San05-git/newslack.git'
            }
        }
        stage('Build'){
            steps{
                dir('newslack'){
                    bat 'mvn clean install'
                }
            }
            }
        stage('Test'){
            steps{
                dir('newslack'){
                    bat 'mvn test'
                }
            }
        }    
    }
}