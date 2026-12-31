pipeline {
    agent any
    
    tools {
        maven 'maven3'
    }
    
    environment {
        SCANNER_HOME = tool "sonar-scan"
    }

    stages {
        stage('checkout code') {
            steps {
                git branch: 'main', url: 'https://github.com/SivaBala-R/Multi-Tier-With-Database.git'
            }
        }
        stage('compile') {
            steps {
                sh "mvn compile"
            }
        }
        stage('test') {
            steps {
                sh "mvn test -DskipTests"
            }
        }
        stage('trivy file system scan'){
            steps {
                sh "trivy fs --format table -o ts.html ."
            }
        }
        stage('SonarQube'){
            steps {
                withSonarQubeEnv('sonar') {
                    sh '''$SCANNER_HOME/bin/sonar-scanner -Dsonar.projectKey=MyProject -Dsonar.projectName=MyProject \
                          -Dsonar.java.binaries=target'''
                }
            }
        }
        stage('Build & Publish to Nexus'){
            steps {
                withMaven(globalMavenSettingsConfig: 'devopsshack-settings', maven: 'maven3', traceability: true) {
                    sh "mvn deploy"
                }
            }
        }
        stage('Build & tag docker image'){
            steps {
                script {
                    withDockerRegistry(credentialsId: 'docker-cred') {
                        sh "docker build -t siva3344/bankapp:latest ."
                    }
                }
            }
        }
        // stage('trivy image scan'){
        //     steps {
        //         sh "trivy image --format table -o image.html siva3344/bankapp:latest"
        //     }
        // }
        stage('push docker image'){
            steps {
                script {
                    withDockerRegistry(credentialsId: 'docker-cred') {
                        sh "docker push siva3344/bankapp:latest"
                    }
                }
            }
        }
        stage('Eks deploy'){
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'devopsshack-cluster', contextName: '', credentialsId: 'k8s-token', namespace: 'webapps', serverUrl: '']]) {
                    sh "kubectl -f apply ds.yml"
                    sleep 30
                }
            }
        }
        stage('Eks deloly verify'){
            steps {
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'devopsshack-cluster', contextName: '', credentialsId: 'k8s-token', namespace: 'webapps', serverUrl: '']]) {
                    sh "kubectl get svc"
                }
            }
        }
    }
}
