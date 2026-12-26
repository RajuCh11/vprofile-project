pipeline {
    agent any
    tools {
        maven "MAVEN3.9"
        jdk "JDK17"
    }
    
    environment {
        SNAP_REPO = 'vprofile-snapshot'
		NEXUS_USER = 'admin'
		NEXUS_PASS = 'Rajupatel@11'
		RELEASE_REPO = 'vprofile-release'
		CENTRAL_REPO = 'vpro-maven-central'
		NEXUSIP = '172.31.2.19'
		NEXUSPORT = '8081'
		NEXUS_GRP_REPO = 'vprofile-group'
        NEXUS_LOGIN = 'nexusid'
    }

    stages {
        stage('Build'){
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
        stage('test'){
            steps {
                sh 'mvn -s settings.xml test'
            }
        }
        stage('checkstyle'){
            steps {
                sh 'mvn -s settings.xml checkstyle:checkstyle' 
            }
        }
    }
}