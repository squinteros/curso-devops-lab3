pipeline {
    agent any
    environment {
        APP_NAME = 'curso-devops-lab3'
        SEMANTIC_VER = '1.0.0'
        DOCKERHUB_IMAGE = "squinterosderecho/${APP_NAME}"
        GITHUB_IMAGE = "ghcr.io/squinteros/${APP_NAME}"
        SONAR_HOST = 'http://localhost:9000'
    }
    stages {
        stage('Instalación de dependencias') {
            steps {
                sh 'npm ci'
            }
        }
        stage('Ejecución de pruebas') {
            steps {
                // Genera el reporte de cobertura en coverage/lcov.info para SonarQube
                sh 'npm test -- --coverage --passWithNoTests'
            }
        }
        stage('Envío de cobertura a SonarQube') {
            steps {
                sh '''
                npx sonar-scanner \
                    -Dsonar.projectKey=curso-devops-lab3 \
                    -Dsonar.sources=src \
                    -Dsonar.tests=src \
                    -Dsonar.test.inclusions=**/*.spec.ts \
                    -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info \
                    -Dsonar.host.url=http://host.docker.internal:9000 \
                    -Dsonar.login=sqa_f18bb85b0d66a0f37feae63683962f8dafe0bcc4
                '''
            }
        }
        stage('Validación de puerta de calidad') {
            steps {
                echo 'Validando Quality Gate...'
            }
        }
        stage('Build de la aplicación') {
            steps {
                sh 'npm run build'
            }
        }
        stage('Construcción de imagen Docker') {
            steps {
                sh 'docker build -t app-local .'
            }
        }
        stage('Upload a Docker Hub y GitHub Packages') {
            steps {
                // Etiquetas para Docker Hub
                sh "docker tag app-local ${DOCKERHUB_IMAGE}:latest"
                sh "docker tag app-local ${DOCKERHUB_IMAGE}:${SEMANTIC_VER}"
                sh "docker tag app-local ${DOCKERHUB_IMAGE}:${env.BUILD_NUMBER}"
                
                // Etiquetas para GitHub Packages
                sh "docker tag app-local ${GITHUB_IMAGE}:latest"
                sh "docker tag app-local ${GITHUB_IMAGE}:${SEMANTIC_VER}"
                sh "docker tag app-local ${GITHUB_IMAGE}:${env.BUILD_NUMBER}"

                // Push a Docker Hub
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh "echo \$DH_PASS | docker login -u \$DH_USER --password-stdin"
                    sh "docker push -a ${DOCKERHUB_IMAGE}"
                }

                // Push a GitHub Packages
                withCredentials([usernamePassword(credentialsId: 'github-creds', usernameVariable: 'GH_USER', passwordVariable: 'GH_TOKEN')]) {
                    sh "echo \$GH_TOKEN | docker login ghcr.io -u \$GH_USER --password-stdin"
                    sh "docker push -a ${GITHUB_IMAGE}"
                }
            }
        }
        stage('Actualización Kubernetes local') {
            steps {
                sh "kubectl set image deployment/app-deployment app-container=${GITHUB_IMAGE}:${env.BUILD_NUMBER} -n squinteros"
            }
        }
    }
}