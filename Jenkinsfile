pipeline {
    agent any

    stages {
        stage('SCM') {
            steps {
                git 'https://github.com/awskaizen02/shalini-dd.git'
            }
        }
        stage('Build Maven') {
            steps {
                sh 'mvn clean'
                sh 'mvn install'
            }
        }  
         stage('Build Docker Image') {
            steps {
                script{
                    app=docker.build("dockerpandian/c27")
                    app.inside{
                        sh 'echo $(curl localhost:8080)'
                    }
                }
            }
        } 
       stage('Deploy to DockerHub') {
    steps {
        script {
            docker.withRegistry(
                'https://index.docker.io/v1/',
                'dd'
            ) {
                app.push("${env.BUILD_NUMBER}")
                app.push("latest")
            }
        }
    }
}
            }
        }    


