pipeline {
    agent any
    stages {
        stage("Build + test") {
            steps {
                bat ".\\mvnw -f pom.xml -B clean test"
            }
        }
        stage("package jar") {
            steps {
                bat ".\\mvnw -f pom.xml -B -DskipTests package"
                archiveArtifacts artifacts: "target/*.jar", fingerprint: true
            }
        }
    }
  }
