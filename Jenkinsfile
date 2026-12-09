pipeline {
    agent any
    stages {
        stage("Build + test") {
            steps {
                sh "./mvnw -F pom.xml -B clean test"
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
