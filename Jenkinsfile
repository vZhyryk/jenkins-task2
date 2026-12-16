def jobName = env.JOB_NAME

pipeline {
    agent any
    environment {
        APP_PORT = '9090'
    }
    tools { 
        maven 'Apache Maven 3.8.7'
    }
  
    stages {
        stage('Build') {
            steps {
                sh 'mvn -B clean package -DskipTests'
            }
        }
        stage('Integration Test') {
            parallel {
                stage(runStageName) {
                    agent any
                    options {
                        timeout(time: 60, unit: "SECONDS")
                    }                  
                    steps {
                          script {
                              try {
                                  dir("${env.JENKINS_HOME}/workspace/${jobName}/target") {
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
