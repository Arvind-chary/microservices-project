pipeline {
    agent any

    stages {

        stage('Deploy To Kubernetes') {
            steps {
                withKubeCredentials(
                    kubectlCredentials: [[
                        caCertificate: '',
                        clusterName: 'EKS-1',
                        contextName: '',
                        credentialsId: 'k8-token',
                        namespace: 'webapps',
                        serverUrl: 'https://19E4A0452E5021AE0680FB5A3330172B.gr7.ap-south-1.eks.amazonaws.com'
                    ]]
                ) {
                    sh 'kubectl apply -f deployment-service.yml'
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                withKubeCredentials(
                    kubectlCredentials: [[
                        caCertificate: '',
                        clusterName: 'EKS-1',
                        contextName: '',
                        credentialsId: 'k8-token',
                        namespace: 'webapps',
                        serverUrl: 'https://19E4A0452E5021AE0680FB5A3330172B.gr7.ap-south-1.eks.amazonaws.com'
                    ]]
                ) {
                    sh 'kubectl get deployments -n webapps'
                    sh 'kubectl get pods -n webapps'
                    sh 'kubectl get svc -n webapps'
                }
            }
        }
    }
}
