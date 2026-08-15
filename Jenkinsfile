pipeline {
  agent any

  parameters {
    string(name: 'AWS_REGION', defaultValue: 'us-east-1', description: 'AWS region containing the EKS cluster')
    string(name: 'EKS_CLUSTER_NAME', defaultValue: 'example-eks-cluster', description: 'Target EKS cluster')
    string(name: 'AWS_CREDENTIALS_ID', defaultValue: 'aws-credentials', description: 'Jenkins AWS credential ID')
    string(name: 'AWS_ROLE_ACCOUNT_ID', defaultValue: '', description: 'Optional AWS account ID for role assumption')
    string(name: 'AWS_ROLE_NAME', defaultValue: '', description: 'Optional IAM role name')
    string(name: 'NAMESPACE', defaultValue: 'observability', description: 'Kubernetes namespace')
    string(name: 'GRAFANA_CHART', defaultValue: 'grafana/grafana', description: 'Grafana Helm chart')
    string(name: 'PROMETHEUS_CHART', defaultValue: 'prometheus-community/prometheus', description: 'Prometheus Helm chart')
  }

  options {
    buildDiscarder(logRotator(numToKeepStr: '15'))
    disableConcurrentBuilds()
  }

  stages {
    stage('Prepare') {
      steps {
        script {
          def cfg = [credentials: params.AWS_CREDENTIALS_ID, region: params.AWS_REGION]
          if (params.AWS_ROLE_ACCOUNT_ID?.trim() && params.AWS_ROLE_NAME?.trim()) {
            cfg.roleAccount = params.AWS_ROLE_ACCOUNT_ID.trim()
            cfg.role = params.AWS_ROLE_NAME.trim()
          }
          withAWS(cfg) {
            sh "aws eks update-kubeconfig --region '${params.AWS_REGION}' --name '${params.EKS_CLUSTER_NAME}'"
          }
        }
        sh "kubectl create namespace '${params.NAMESPACE}' --dry-run=client -o yaml | kubectl apply -f -"
        sh 'helm repo add grafana https://grafana.github.io/helm-charts --force-update'
        sh 'helm repo add prometheus-community https://prometheus-community.github.io/helm-charts --force-update'
        sh 'helm repo update'
      }
    }

    stage('Deploy Grafana') {
      steps {
        sh "helm upgrade --install grafana '${params.GRAFANA_CHART}' -f values/grafana-values.yaml -n '${params.NAMESPACE}'"
      }
    }

    stage('Deploy Prometheus') {
      steps {
        sh "helm upgrade --install prometheus '${params.PROMETHEUS_CHART}' -f values/prometheus-values.yaml -n '${params.NAMESPACE}'"
      }
    }

    stage('Verify') {
      steps {
        sh "kubectl get pods,pvc -n '${params.NAMESPACE}'"
        sh "helm list -n '${params.NAMESPACE}'"
      }
    }
  }
}
