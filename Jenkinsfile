pipeline {
    agent any

    environment {
        GITHUB_REPO_URL = 'https://github.com/26310501009-cmd/https-github.com-ten-tai-khoan-quan-ly-nha-tro.git'
        APP_NAME = 'quan-ly-nha-tro'
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Dang checkout ma nguon tu: ${env.GITHUB_REPO_URL}"
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    userRemoteConfigs: [[
                        credentialsId: 'github-https',
                        url: 'https://github.com/26310501009-cmd/https-github.com-ten-tai-khoan-quan-ly-nha-tro.git'
                    ]]
                ])
            }
        }

        stage('Build') {
            steps {
                bat '''
                    python --version
                    if not exist .venv python -m venv .venv
                    call .venv\\Scripts\\activate.bat
                    python -m pip install --upgrade pip
                    if exist requirements.txt pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Tam bo qua stage Test de kiem tra Checkout'
            }
        }

        stage('Package') {
            steps {
                echo 'Tam bo qua stage Package'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Tam bo qua stage Deploy'
            }
        }

        stage('Smoke test') {
            steps {
                echo 'Tam bo qua stage Smoke test'
            }
        }
    }

    post {
        success {
            echo "Checkout thanh cong repo ${env.GITHUB_REPO_URL} o build #${BUILD_NUMBER}."
        }
        failure {
            echo "Build #${BUILD_NUMBER} that bai cho repo ${env.GITHUB_REPO_URL}. Kiem tra Console Output."
        }
    }
}
