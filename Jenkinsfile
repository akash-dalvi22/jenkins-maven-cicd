pipeline{
    agent any
    stages{
        stage("Git Checkout"){
            steps{
                git branch: 'main', url: 'https://github.com/akash-dalvi22/jenkins-maven-cicd.git'
            }
        }
        stage("Clean Workspace"){
            steps{
                mvn clean
            }
        }
        stage("Build"){
            steps{
                mvn compile
            }
        }
        stage("Test"){
            steps{
                mvn test
            }
        }
    }
}