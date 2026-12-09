pipeline {
    agent any
    stages {
        stage("Build + test") {
            steps {
                cmd ".\\mvnw -f pom.xml -B clean test"
            }
        }
        stage("package jar") {
            steps {
                cmd ".\\mvnw -f pom.xml -B -DskipTests package"
                archiveArtifacts artifacts: "target/*.jar", fingerprint: true
            }
        }
    }
  }
