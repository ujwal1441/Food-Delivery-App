pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        STAGING_DIR = "${HOME}/jenkins-staging/Food-Delivery-App"
    }

    stages {
        stage('1. Checkout') {
            steps {
                echo 'Retrieving source code from GitHub'
                checkout scm
            }
        }

        stage('2. Validation') {
            steps {
                echo 'Validating application files'
                sh '''
                    set -e
                    for file in index.html style.css script.js; do
                        if [ ! -f "$file" ]; then
                            echo "Missing required file: $file"
                            exit 1
                        fi
                    done
                    if ! grep -q "Online Food Delivery" index.html; then
                        echo "Application heading validation failed"
                        exit 1
                    fi
                    if ! grep -q "Pizza" index.html || ! grep -q "Burger" index.html; then
                        echo "Required food menu content is missing"
                        exit 1
                    fi
                    echo "Application validation successful"
                '''
            }
        }

        stage('3. Build and Package') {
            steps {
                echo 'Creating application package'
                sh '''
                    set -e
                    rm -f food-delivery.zip
                    zip -r food-delivery.zip index.html style.css script.js
                    echo "Application package created"
                '''
                archiveArtifacts artifacts: 'food-delivery.zip', fingerprint: true
            }
        }

        stage('4. Deploy to Staging') {
            steps {
                echo 'Deploying application to staging'
                sh '''
                    set -e
                    mkdir -p "$STAGING_DIR"
                    rm -rf "$STAGING_DIR"/*
                    unzip -o food-delivery.zip -d "$STAGING_DIR"
                    echo "Deployment to staging successful"
                '''
            }
        }

        stage('5. Smoke Testing') {
            steps {
                echo 'Checking staging deployment'
                sh '''
                    set -e
                    for file in index.html style.css script.js; do
                        if [ ! -f "$STAGING_DIR/$file" ]; then
                            echo "Staging deployment failed: $file not found"
                            exit 1
                        fi
                    done
                    if ! grep -q "Online Food Delivery" "$STAGING_DIR/index.html"; then
                        echo "Staging heading verification failed"
                        exit 1
                    fi
                    if ! grep -q "Pizza" "$STAGING_DIR/index.html" || ! grep -q "Burger" "$STAGING_DIR/index.html"; then
                        echo "Staging food menu verification failed"
                        exit 1
                    fi
                    echo "Staging smoke test passed"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Application deployed and verified in staging.'
        }
        failure {
            echo 'FAILURE: Pipeline execution failed. Check Console Output.'
        }
    }
}
