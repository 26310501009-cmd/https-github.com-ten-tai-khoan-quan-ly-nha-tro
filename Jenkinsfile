pipeline {
    agent any

    environment {
        APP_NAME = 'quan-ly-nha-tro'
        RELEASE_DIR = '/opt/staging/quan-ly-nha-tro/releases' // Hoặc đường dẫn thư mục staging trên máy bạn
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                // Thay lệnh dưới bằng lệnh build thực tế của dự án (ví dụ: mvn -B package -DskipTests, npm ci, dotnet build...)
                sh '<lệnh build theo ngôn ngữ ứng dụng>'
            }
        }

        stage('Test') {
            steps {
                // Thay bằng lệnh chạy tối thiểu 5 unit test và xuất báo cáo JUnit XML (hoặc kết quả test tương đương)
                sh '<lệnh chạy test và xuất báo cáo XML>'
            }
        }

        stage('Package') {
            steps {
                // Đóng gói artifact gắn số build ${BUILD_NUMBER}
                sh '<lệnh đóng gói thành app-${BUILD_NUMBER}.zip hoặc .jar/.tar.gz>'
                archiveArtifacts artifacts: "app-${BUILD_NUMBER}.*", fingerprint: true
            }
        }

        stage('Deploy') {
            steps {
                // Script đưa gói vào releases/${BUILD_NUMBER}, cập nhật bản hiện hành và khởi động lại ứng dụng (cổng khác cổng Jenkins)
                sh "chmod +x ./scripts/deploy.sh && ./scripts/deploy.sh ${BUILD_NUMBER}"
            }
        }

        stage('Smoke test') {
            steps {
                // Script gọi endpoint kiểm tra sức khỏe (health check); thoát mã lỗi != 0 nếu thất bại để pipeline báo đỏ
                sh "chmod +x ./scripts/smoke.sh && ./scripts/smoke.sh"
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: '**/test-results/*.xml'
        }
        failure {
            echo "Pipeline thất bại ở build #${BUILD_NUMBER}. Kiểm tra Console Output và Test Result."
        }
    }
}