pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'docker build -t flask-app .'
      }
    }
    stage('Test - Bandit (SAST)') {
      steps {
        sh 'bandit -r app.py -f txt -o bandit_report.txt || true'
        sh 'cat bandit_report.txt'
        archiveArtifacts artifacts: 'bandit_report.txt', allowEmptyArchive: true
      }
    }
    stage('Deploy') {
      steps {
        sh '''
          docker network create devsecops-net || true
          docker rm -f flask-app || true
          docker run -d --name flask-app --network devsecops-net -p 5000:5000 flask-app
          sleep 5
        '''
      }
    }
    stage('ZAP Scan') {
      steps {
        sh '''
          docker rm -f zap || true
          docker run --name zap --network devsecops-net ghcr.io/zaproxy/zaproxy:stable \
            sh -c "mkdir -p /zap/wrk && zap-baseline.py -t http://flask-app:5000 -r zap_report.html" || true
          docker cp zap:/zap/wrk/zap_report.html . || true
          docker rm -f zap || true
        '''
        archiveArtifacts artifacts: 'zap_report.html', allowEmptyArchive: true
      }
    }
  }
}
