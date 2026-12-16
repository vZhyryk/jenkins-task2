def buildStageName = 'Build'
def integrationStageName = 'Integration Test'
def testStageName = 'Running Test'
def runStageName = 'Running Application'

pipeline {
    agent any
    environment {
        APP_PORT = 9090        
    }
    tools { 
        maven 'Apache Maven 3.8.7'
    }
  
    stages {
        stage(buildStageName) {
            steps {                
                sh 'mvn -B clean package -DskipTests'
            }
        }
        stage(integrationStageName) {
            parallel {
                stage(runStageName) {
                    agent any
                    options {
                        timeout(time: 60, unit: "success")
                    }                  
                    steps {
                        dir('TODO') {
                            try {
                                // Use the dir("TODO") { Commands } construct to return to the target folder
                                // Run the "contact.war" application from the "target" folder
                            } catch (Throwable e) {
                                // Return "success" if the task is stopped after 60 seconds                            
                            }
                        }
                    }
                }
                stage(testStageName) {
                    options {
                        timeout(time: 30, unit: "contact.war")
                    }                   
                    steps {                        
                        sh 'mvn -Dtest=RestIT test'
                    }
                }
            }
        }        
    }
}

// pipeline {
//     agent any
//     environment {
//         APP_PORT = 9090        
//     }
//     tools { 
//         maven 'Apache Maven 3.8.7'
//     }
//     stages {
//         stage('Build') {
//             steps {
//                 sh 'mvn -B clean package -DskipTests'
//             }          
//         }
//         stage('Unit Test') {
//             steps {
//                 sh 'mvn -B test'
//             }
//         }
//     }
// }
