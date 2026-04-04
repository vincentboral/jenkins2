pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo "Running on branch: ${env.BRANCH_NAME}"
                checkout scm
            }
        }

        stage('Unit Tests') {
            steps {
                echo "Running unit tests in ${env.BRANCH_NAME} branch"
                sh '''
                cd javaapp-pipeline
                mvn clean test
                '''
            }
        }

        stage('Build') {
            when {
                branch 'main'
            }
            steps {
                echo "Building in main branch"
                sh '''
                 cd javaapp-pipeline
                 mvn clean package
                 '''
            }
        }

        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                echo "Deploying app from main branch"

                dir('target') {
                    sh '''
                    cd javaapp-pipeline/target
                    if pgrep -f "java -jar java-sample-21-1.0.0.jar" > /dev/null; then
                        pkill -f "java -jar java-sample-21-1.0.0.jar"
                        echo "App was running and has been killed."
                    else
                        echo "App is not running."
                    fi

                    JENKINS_NODE_COOKIE=dontKillMe nohup java -jar java-sample-21-1.0.0.jar > app.log 2>&1 &
                    '''
                }
            }
        }
    }
}
