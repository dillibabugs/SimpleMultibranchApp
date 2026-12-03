pipeline {

    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        APP_NAME = 'simple-multibranch-app'
        APP_VERSION = '1.0'
    }

    stages {

        // STAGE 1: INITIALIZE

        stage('Initialize') {
            steps {
                script {

                    echo '======================================'
                    echo '       MULTIBRANCH PIPELINE'
                    echo '======================================'

                    echo "Branch      : ${env.BRANCH_NAME}"
                    echo "Build Number: ${env.BUILD_NUMBER}"

                    if (env.BRANCH_NAME == 'dev') {
                        env.BUILD_ENV = 'DEV'
                        env.CONFIG_FILE = 'config/dev.properties'
                    }
                    else if (env.BRANCH_NAME == 'qa') {
                        env.BUILD_ENV = 'QA'
                        env.CONFIG_FILE = 'config/qa.properties'
                    }
                    else if (env.BRANCH_NAME == 'staging') {
                        env.BUILD_ENV = 'STAGING'
                        env.CONFIG_FILE = 'config/staging.properties'
                    }
                    else if (env.BRANCH_NAME == 'main') {
                        env.BUILD_ENV = 'PROD'
                        env.CONFIG_FILE = 'config/prod.properties'
                    }
                    else {
                        error "Unsupported branch: ${env.BRANCH_NAME}"
                    }

                    echo "Environment : ${env.BUILD_ENV}"
                    echo "Config File : ${env.CONFIG_FILE}"

                    if (!env.BUILD_ENV || !env.CONFIG_FILE) {
                        error "Environment configuration was not assigned"
                    }

                    echo "Branch configuration successful"
                    echo '======================================'
                }
            }
        }

        // STAGE 2: CHECKOUT VALIDATION

        stage('Checkout Validation') {
            steps {
                sh '''
                    set -e

                    echo "Checking project files..."

                    echo "Branch: $BRANCH_NAME"
                    echo "Environment: $BUILD_ENV"
                    echo "Config: $CONFIG_FILE"

                    test -f Jenkinsfile
                    test -f app.sh
                    test -f "$CONFIG_FILE"

                    echo "Project files validated successfully"
                '''
            }
        }

        // STAGE 3: LOAD ENVIRONMENT

        stage('Load Environment') {
            steps {
                sh '''
                    set -e

                    echo "Loading environment configuration"

                    echo "Configuration: $CONFIG_FILE"

                    cat "$CONFIG_FILE"

                    grep -q '^environment=' "$CONFIG_FILE"
                    grep -q '^application.name=' "$CONFIG_FILE"
                    grep -q '^server.port=' "$CONFIG_FILE"

                    echo "Configuration validation successful"
                '''
            }
        }

        // STAGE 4: BUILD

        stage('Build') {
            steps {
                sh '''
                    set -e

                    echo "Starting application build"

                    mkdir -p build

                    cat > build/build-info.txt <<EOF
Application=$APP_NAME
Version=$APP_VERSION
Environment=$BUILD_ENV
Branch=$BRANCH_NAME
BuildNumber=$BUILD_NUMBER
EOF

                    echo "Build completed successfully"

                    cat build/build-info.txt
                '''

                archiveArtifacts artifacts: 'build/build-info.txt',
                                 fingerprint: true
            }
        }

        // STAGE 5: TEST

        stage('Test') {
            steps {
                sh '''
                    set -e

                    echo "Running application tests"

                    test -f build/build-info.txt

                    grep -q "Environment=$BUILD_ENV" build/build-info.txt

                    grep -q "Application=$APP_NAME" build/build-info.txt

                    echo "PASS: Build artifact exists"
                    echo "PASS: Environment is correct"
                    echo "PASS: Application name is correct"

                    echo "All tests passed successfully"
                '''
            }
        }

        // STAGE 6: RUN APPLICATION

        stage('Run Application') {
            steps {
                sh '''
                    set -e

                    chmod +x app.sh

                    ./app.sh "$BUILD_ENV" "$BRANCH_NAME"
                '''
            }
        }

    }

    // POST BUILD ACTIONS

    post {

        success {
            echo '======================================'
            echo '          BUILD SUCCESSFUL'
            echo '======================================'

            echo "Application : ${env.APP_NAME}"
            echo "Branch      : ${env.BRANCH_NAME}"
            echo "Environment : ${env.BUILD_ENV}"
            echo "Build Number: ${env.BUILD_NUMBER}"

            echo '======================================'
        }

        failure {
            echo '======================================'
            echo '             BUILD FAILED'
            echo '======================================'

            echo "Branch      : ${env.BRANCH_NAME}"
            echo "Environment : ${env.BUILD_ENV}"

            echo '======================================'
        }

        always {
            echo "Pipeline execution completed"
            echo "Branch: ${env.BRANCH_NAME}"
            echo "Build: ${env.BUILD_NUMBER}"
        }
    }
}
