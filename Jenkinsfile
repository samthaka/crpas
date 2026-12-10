pipeline {
    agent any

    environment {
        EC2_HOST = '16.170.211.172'
        EC2_USER = 'ubuntu'
        REMOTE_APP_DIR = '/home/ubuntu/crpas'
        DEPLOY_CRED_ID = 'crpas-ec2-deploy-key'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test on Kali') {
            environment {
                SECRET_KEY = 'ci-test-only-not-for-production'
                ALLOWED_HOSTS = 'localhost,127.0.0.1,testserver'
            }
            steps {
                sh '''
                    set -e
                    if command -v poetry >/dev/null 2>&1 && [ -f pyproject.toml ]; then
                        poetry run pytest
                    elif [ -d .venv ]; then
                        .venv/bin/pytest
                    elif [ -d venv ]; then
                        venv/bin/pytest
                    else
                        pytest
                    fi
                '''
            }
        }

        stage('Deploy to EC2') {
            when {
                branch 'main'
            }
            steps {
                sshagent(credentials: [DEPLOY_CRED_ID]) {
                    sh '''
                        set -e
                        ssh -o StrictHostKeyChecking=yes "${EC2_USER}@${EC2_HOST}" << 'EOF'
                            set -e
                            cd "${REMOTE_APP_DIR}"
                            git pull --ff-only
                            docker compose -f docker-compose.prod.yml up -d --build
                            docker compose -f docker-compose.prod.yml exec -T web python manage.py migrate --noinput
                            docker compose -f docker-compose.prod.yml exec -T nginx nginx -t
                            docker compose -f docker-compose.prod.yml exec -T nginx nginx -s reload
EOF
                    '''
                }
            }
        }
    }

    post {
        failure {
            echo "Pipeline failed for ${env.JOB_NAME} #${env.BUILD_NUMBER}. Production deployment on ${EC2_HOST} was halted if failure occurred before deploy."
        }
    }
}