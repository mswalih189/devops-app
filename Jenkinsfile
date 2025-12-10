pipeline {
    agent any

    environment {
        // CHANGE these if your names are different
        DOCKERHUB_USER  = 'swalih189'          // your Docker Hub username
        IMAGE_NAME      = 'devops-app'         // Docker Hub repo name
        IMAGE_TAG       = "${BUILD_NUMBER}"
        DOCKER_IMAGE    = "${DOCKERHUB_USER}/${IMAGE_NAME}"

        KUBE_DEPLOYMENT = 'devops-app'         // Kubernetes Deployment name
        KUBE_CONTAINER  = 'devops-app'         // Container name in that Deployment
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                  docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} .
                  docker tag ${DOCKER_IMAGE}:${IMAGE_TAG} ${DOCKER_IMAGE}:latest
                """
            }
        }

        stage('Login & Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                 usernameVariable: 'DH_USER',
                                                 passwordVariable: 'DH_PASS')]) {
                    sh """
                      echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                      docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                      docker push ${DOCKER_IMAGE}:latest
                    """
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh """
                  kubectl set image deployment/${KUBE_DEPLOYMENT} \
                    ${KUBE_CONTAINER}=${DOCKER_IMAGE}:${IMAGE_TAG} --record
                  kubectl rollout status deployment/${KUBE_DEPLOYMENT}
                """
            }
        }
    }
}

