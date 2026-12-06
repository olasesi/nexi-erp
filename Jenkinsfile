pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        DEPLOY_DIR = '/home/deploy/nexi-erp'
        COMPOSE_FILE = 'docker-compose.prod.yml'
        ENV_FILE = 'api/.env.production'
        HEALTH_URL = 'https://nexi-erp.ahmed-olusesi.com/'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Frontend CI') {
            agent {
                docker {
                    image 'node:20-alpine'
                    reuseNode true
                }
            }
            when {
                anyOf {
                    branch 'develop'
                    branch 'main'
                    changeRequest()
                }
            }
            steps {
                sh '''
                    node -v
                    npm -v
                    npm ci
                    npm run typecheck
                    npm run lint
                    npm run format:check
                    npm run build
                '''
            }
        }

        stage('Deploy') {
            when {
                anyOf {
                    branch 'develop'
                    branch 'main'
                }
            }
            steps {
                sh '''
                    set -eu
                    cd "$DEPLOY_DIR"
                    git fetch origin
                    git reset --hard "origin/${BRANCH_NAME}"
                    docker compose --env-file "$ENV_FILE" -f "$COMPOSE_FILE" up -d --build --remove-orphans
                    docker compose --env-file "$ENV_FILE" -f "$COMPOSE_FILE" ps
                '''
            }
        }

        stage('Smoke check') {
            when {
                anyOf {
                    branch 'develop'
                    branch 'main'
                }
            }
            steps {
                sh '''
                    set -eu
                    # container health
                    cd "$DEPLOY_DIR"
                    docker compose --env-file "$ENV_FILE" -f "$COMPOSE_FILE" ps

                    # public HTTPS check (retry briefly for startup)
                    i=1
                    while [ "$i" -le 20 ]; do
                        code=$(curl -sS -o /dev/null -w "%{http_code}" "$HEALTH_URL" || true)
                        echo "health attempt $i: $code"
                        if [ "$code" = "200" ]; then
                            exit 0
                        fi
                        i=$((i+1))
                        sleep 3
                    done
                    echo "Health check failed"
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}