pipeline {
  agent any

  environment {
    APP_NAME       = 'devops-lab-app'
    DOCKER_IMAGE   = "${APP_NAME}:${BUILD_NUMBER}"
    CONTAINER_NAME = 'devops-app-container'
    APP_PORT       = '3000'
  }

  tools { nodejs 'NodeJS-26' }

  options { timeout(time: 30, unit: 'MINUTES') }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        sh 'ls -la'
      }
    }

    stage('Install Dependencies') {
      steps {
        sh '''
          node --version
          npm --version
          npm ci
        '''
      }
    }

    stage('Run Tests') {
      steps { sh 'npm test' }
      post {
        failure { echo 'Tests FAILED. Not deploying.' }
      }
    }

    stage('Build Docker Image') {
      steps {
        sh """
          docker build -t ${DOCKER_IMAGE} -t ${APP_NAME}:latest .
          docker images | grep ${APP_NAME}
        """
      }
    }

    stage('Deploy') {
      steps {
        sh """
          docker stop ${CONTAINER_NAME} || true
          docker rm ${CONTAINER_NAME} || true
          docker run -d \\
            --name ${CONTAINER_NAME} \\
            -p ${APP_PORT}:3000 \\
            -e BUILD_NUMBER=${BUILD_NUMBER} \\
            --restart unless-stopped \\
            ${DOCKER_IMAGE}
        """
      }
    }

    stage('Health Check') {
      steps {
        sh """
          sleep 5
          docker exec ${CONTAINER_NAME} wget -q -O- http://localhost:3000/health
        """
      }
    }
  }

  post {
    success { echo "PIPELINE SUCCEEDED - Build #${BUILD_NUMBER}, app at http://localhost:${APP_PORT}" }
    failure { echo 'PIPELINE FAILED - check the console output.' }
    always  { sh 'docker image prune -f || true' }
  }
}
