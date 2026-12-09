pipeline {
    agent any
    stages {
        stage("Build + test") {
          steps {

            sh "./mvnw -F pom.xml -B clean test"

            }

        post {
            always {
                junit "target/surefire-reports/*.xml"
              }
          }
          }
          stage("package jar") {
              steps {
                  sh "./mvnw -f pom.xml -B -DskipTests package"
                  archiveArtifacts artifacts: "target/*.jar", fingerprint: true
                }
            }
      }
  }
