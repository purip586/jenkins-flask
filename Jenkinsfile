pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/purip586/jenkins-flask.git'
            }
        }

        stage('Install dependencies') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    . venv/bin/activate
                    pytest
                '''
            }
        }

        stage('Deploy Locally') {
            steps {
                sh '''
                    echo "Restarting Flask app..."
                    pkill -f "python app.py" || true
                    nohup venv/bin/python app.py > app.log 2>&1 &
                '''
            }
        }
    }

    post {
        success {
            echo "✅ Flask app deployed successfully on localhost:5000"
        }
        failure {
            echo "❌ Build failed!"
        }
    }
}
