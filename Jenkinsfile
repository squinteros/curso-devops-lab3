pipeline {
    agent any
    environment {
        APP_NAME = 'curso-devops-lab3'
        SEMANTIC_VER = '1.0.0'
        DOCKERHUB_IMAGE = "squinterosderecho/${APP_NAME}"
        GITHUB_IMAGE = "ghcr.io/squinteros/${APP_NAME}"
    }
    stages {
        stage('Instalación de dependencias') {
            agent {
                docker { image 'node:18-alpine' }
            }
            steps {
                sh 'npm ci'
            }
        }
        stage('Ejecución de pruebas') {
            agent {
                docker { image 'node:18-alpine' }
            }
            steps {
                sh 'npm test -- --passWithNoTests'
            }
        }
        stage('Envío de cobertura a SonarQube') {
            steps {
                // Si aún no tienes servidor SonarQube levantado,
                // puedes usar echo de forma temporal para continuar:
                echo 'Enviando cobertura a SonarQube...'
                
                /* Configuración real con servidor SonarQube:
                withSonarQubeEnv('SonarQube') {
                    sh 'npm run sonar'
                }
                */
            }
        }
        stage('Validación de puerta de calidad') {
            steps {
                echo 'Validando Quality Gate...'
                /*
                timeout(time: 1, unit: 'HOURS') {
                    waitForQualityGate abortPipeline: true
                }
                */
            }
        }
        stage('Build de la aplicación') {
            agent {
                docker { image 'node:18-alpine' }
            }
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
                // Etiquetado
                sh "docker tag app-local ${DOCKERHUB_IMAGE}:latest"
                sh "docker tag app-local ${DOCKERHUB_IMAGE}:${SEMANTIC_VER}"
                sh "docker tag app-local ${DOCKERHUB_IMAGE}:${env.BUILD_NUMBER}"
                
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