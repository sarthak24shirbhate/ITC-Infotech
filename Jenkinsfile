pipeline {
  agent any

  stages {

    stage('Build') {
      steps {
        sh 'mvn clean package'
      }
    }

    stage('Select Calendar') {
      steps {
        script {
          if (env.BRANCH_NAME == "release/internal") {
            env.CALENDAR="DAILY"
          } else if (env.BRANCH_NAME == "release/retail") {
            env.CALENDAR="WEEKLY"
          } else if (env.BRANCH_NAME == "release/finance") {
            env.CALENDAR="MONTHLY"
          } else if (env.BRANCH_NAME.startsWith("hotfix")) {
            env.CALENDAR="EMERGENCY"
          } else {
            env.CALENDAR="NORMAL"
          }
        }
      }
    }

    stage('Show Plan') {
      steps {
        sh 'echo Branch=${BRANCH_NAME}'
        sh 'echo Release=${CALENDAR}'
      }
    }

    stage('Approval') {
      when {
        branch "release/finance"
      }
      steps {
        input message: 'Approve Finance Release?'
      }
    }

    stage('Deploy') {
      steps {
        sh 'echo Deploying...'
      }
    }
  }
}
