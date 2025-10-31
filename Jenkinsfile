pipeline {
    agent any
    environment {
        IMAGE = "victorchen/dotnet-demo"
        TAG = "${BUILD_NUMBER}"
}
stages {
    stage('Build') {
        steps {
            sh 'docker build -t $IMAGE:$TAG ./app/dotnet-app
        }
}
stage('Push to Minikube') {
    step {
        sh '''
        eval $(minikube docker-env)
        docker tag $IMAGE:$TAG $IMAGE:$TAG
        '''
    }
}
stage('Deploy to k8s') {
    steps {
        sh 'kubectl apply -f kus/deployment.yml'
        sh 'kubectl set image deployment/dotnet-app dotnet-app=$IMAGE:$TAG'
    }
   }
 }
}
