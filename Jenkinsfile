pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    parameters {
        string(
            name: 'BRANCH_NAME',
            defaultValue: 'main',
        )
    }

    environment {
        APP_NAME = "hello-jenkins"
        REMOTE_USER = "username"
        REMOTE_HOST = "ip_address"
        REMOTE_DIR  = "/home/ec2-user/deployments"
        JAR_NAME = "hello-jenkins-1.0-SNAPSHOT.jar"
    }

    stages {

        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout Code') {
            steps {
                git branch: "${params.BRANCH_NAME}",
                url: 'your_github_url'
            }
        }

        stage('Verify Java & Maven') {
            steps {
                sh 'java -version'
                sh 'mvn -version'
            }
        }

        stage('Build Application') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Verify Output') {
            steps {
                sh '''
                    if [ -f target/${JAR_NAME} ]; then
                        echo "JAR file generated successfully"
                    else
                        echo "JAR generation failed"
                        exit 1
                    fi
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh 'mvn test'
            }

            post {
                success {
                    echo 'Tests Passed'
                }

                failure {
                    echo 'Tests Failed'
                }
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true

                sh '''
                    mkdir -p /var/lib/jenkins/build-artifacts
                    cp target/*.jar /var/lib/jenkins/build-artifacts/
                '''
            }
        }

        stage('Deploy To Test Server') {
            steps {

                sshagent(credentials: ['ec2-ssh-key']) {

                    sh script: """
                    #!/bin/bash
                    set -ux

                    SERVER="${REMOTE_USER}@${REMOTE_HOST}"
                    DIR="${REMOTE_DIR}"

                    ssh -o StrictHostKeyChecking=no \$SERVER "mkdir -p \$DIR"
                    scp -o StrictHostKeyChecking=no target/${JAR_NAME} \$SERVER:\$DIR/app.jar
                    """
                }
            }
        }
    }

    post {

        success {
            echo 'Pipeline executed successfully'
        }

        failure {
            echo 'Pipeline failed'
        }

        always {
            cleanWs()
        }
    }
}
