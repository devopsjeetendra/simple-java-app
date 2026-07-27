pipeline {
    agent any

    tools {
        jdk 'jdk11'
        maven 'maven3'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy to Nexus') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'nexus-credentials',
                        usernameVariable: 'admin',
                        passwordVariable: 'admin123'
                    )
                ]) {
                    sh '''
                    mkdir -p "$WORKSPACE/.m2"

                    printf '%s\n' \
                    '<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0">' \
                    '  <servers>' \
                    '    <server>' \
                    '      <id>nexus-releases</id>' \
                    "      <username>${NEXUS_USER}</username>" \
                    "      <password>${NEXUS_PASSWORD}</password>" \
                    '    </server>' \
                    '  </servers>' \
                    '</settings>' \
                    > "$WORKSPACE/.m2/settings.xml"

                    mvn deploy -s "$WORKSPACE/.m2/settings.xml"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build and Nexus deployment completed successfully.'
        }

        failure {
            echo 'Pipeline failed. Check the failed stage console output.'
        }

        always {
            sh 'rm -f "$WORKSPACE/.m2/settings.xml"'
        }
    }
}
