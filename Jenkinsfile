
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout Verification') {
            steps {
                echo 'GitHub checkout completed successfully.'
                sh 'git --version'
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Docker Verification') {
            steps {
                sh 'docker --version'
            }
        }

        stage('Trivy Verification') {
            steps {
                sh 'trivy --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Flask application image...'
                sh '''
                    docker build \
                      --no-cache \
                      -t devops27-flask-app:alpine-secure \
                      ./app
                '''
            }
        }

        stage('Trivy Full Vulnerability Scan') {
            steps {
                echo 'Scanning all vulnerability severity levels...'
                sh '''
                    trivy image \
                      --image-src docker \
                      --scanners vuln \
                      --severity UNKNOWN,LOW,MEDIUM,HIGH,CRITICAL \
                      --timeout 10m \
                      --exit-code 1 \
                      devops27-flask-app:alpine-secure
                '''
            }
        }
    }

    post {
        success {
            echo 'Build and security scan completed successfully. No vulnerabilities detected.'
        }

        failure {
            echo 'Pipeline failed. Check the build and Trivy scan logs.'
        }
    }
}
