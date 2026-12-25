
pipeline {

    agent any

    tools {
        dotnetsdk 'DotNet-10'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking code'
                git branch: 'master',
                    url: 'https://github.com/VK-ADITHYA/jenkins-project3'
            }
        }

        stage('Build') {
            steps {
                echo 'Building code'
                sh 'dotnet restore'
                sh 'dotnet build --configuration Release'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing code'
                sh 'dotnet test --configuration Release'
            }
        }

        stage('Publish Artifacts') {
            steps {
                echo 'Publishing application'

                sh '''
                    dotnet publish -c Release -o publish
                '''

                archiveArtifacts artifacts: 'publish/**'
            }
        }

        stage('Deploy to DEV') {
            steps {
                echo 'Deploying to DEV'

                sh '''
                    mkdir -p dev
                    cp -r publish/* dev/

                    pkill -f '[D]otNetHelloWorld.dll' || true

                    JENKINS_NODE_COOKIE=dontKillMe nohup dotnet dev/DotNetHelloWorld.dll \
                    --urls http://0.0.0.0:8081 \
                    > dev/app.log 2>&1 < /dev/null &
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}
