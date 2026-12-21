def jobName = env.JOB_NAME

pipeline {
    agent any
    environment {
        APP_PORT = '9090'
    }  
    stages {
        stage('Build') {
            steps {
                sh 'mvn -B clean package -DskipTests'
                stash includes: "target/*.war', name: 'war_file'
            }
        }
        stage('Integration Test') {
            parallel {
                stage('Running Application') {
                    agent any
                    options {
                        timeout(time: 60, unit: "SECONDS")
                    }                  
                    steps {
                          unstash 'war_file'
                          script {
                              try {
                                  dir("target") {
                                      sh 'pwd'
                                      sh 'java -jar contact.war'
                                  }
                              } catch (Throwable e) {
                                  echo "Application stopped after 60 seconds: ${e}"
                                  currentBuild.result = 'SUCCESS'
                              }
                          }
                    }
                }
                stage('Running Test') {
                    steps {
                        sleep 30
                        sh 'mvn -B -Dtest=RestIT test'
                    }
                }
            }
        }        
    }
}
