pipeline {
    agent any

    tools {
        maven 'MAVEN3.9'
        jdk 'JDK17'
    }

    environment {
        SNAP_REPO       = 'vprofile-snapshot'
        NEXUS_USER      = 'admin'
        NEXUS_PASS      = 'Rajupatel@11'
        RELEASE_REPO    = 'vprofile-release'
        CENTRAL_REPO    = 'vpro-maven-central'
        NEXUSIP         = '172.31.2.19'
        NEXUSPORT       = '8081'
        NEXUS_GRP_REPO  = 'vprofile-group'
        NEXUS_LOGIN     = 'nexusid'
        SONARSERVER     = 'sonarserver'
        SONARSCANNER    = 'sonarscaner'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -s settings.xml -DskipTests install'
            }
            post {
                success {
                    echo 'archive build artifacts'
                    archiveArtifacts artifacts: '**/*.war'
                }
            }
        }

        stage('test') {
            steps {
                sh 'mvn -s settings.xml test'
            }
        }

        stage('checkstyle') {
            steps {
                sh 'mvn -s settings.xml checkstyle:checkstyle'
            }
        }

        stage('sonar analysis') {
            environment {
                scannerHome = tool "${SONARSCANNER}"
            }
            steps {
                withSonarQubeEnv("${SONARSERVER}") {
                    sh """${scannerHome}/bin/sonar-scanner \
                        -Dsonar.projectKey=vprofile \
                        -Dsonar.projectName=vprofile \
                        -Dsonar.projectVersion=1.0 \
                        -Dsonar.sources=src/ \
                        -Dsonar.java.binaries=target/classes \
                        -Dsonar.junit.reportPaths=target/surefire-reports \
                        -Dsonar.jacoco.reportPaths=target/jacoco.exec \
                        -Dsonar.java.checkstyle.reportPaths=target/checkstyle-result.xml
                    """
                }
            }
        }
    }
}