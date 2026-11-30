// Création d'un vCluster depuis un formulaire Jenkins ("Build with Parameters")
pipeline {
  agent {
    kubernetes {
      yaml '''
apiVersion: v1
kind: Pod
spec:
  serviceAccountName: vcluster-creator
  containers:
  - name: tools
    image: python:3.12-slim
    command: ["sleep"]
    args: ["infinity"]
'''
      defaultContainer 'tools'
    }
  }

  parameters {
    string(name: 'VC_NAME',        defaultValue: '',        description: 'Nom du vCluster (minuscules, chiffres, tirets, 30 caractères max)')
    choice(name: 'ENV_TYPE',       choices: ['dev', 'prod'], description: 'dev = stockage 1 réplica, prod = 3 réplicas')
    choice(name: 'CP_REPLICAS',    choices: ['1', '3'],      description: 'Nombre de control planes (3 = haute disponibilité)')
    string(name: 'CPU_REQUEST',    defaultValue: '1',       description: 'CPU garanti pour les applications (cœurs)')
    string(name: 'CPU_MAX',        defaultValue: '2',       description: 'CPU maximum pour les applications (cœurs)')
    string(name: 'RAM_REQUEST_GI', defaultValue: '1',       description: 'RAM garantie pour les applications (Gi)')
    string(name: 'RAM_MAX_GI',     defaultValue: '2',       description: 'RAM maximum pour les applications (Gi)')
    string(name: 'STORAGE_GI',     defaultValue: '10',      description: 'Stockage total pour les applications (Gi)')
    string(name: 'MAX_PODS',       defaultValue: '10',      description: 'Nombre maximum de pods applicatifs')
    string(name: 'K8S_VERSION',    defaultValue: 'v1.30.4', description: 'Version Kubernetes du vCluster')
  }

  environment {
    KUBECTL_VERSION  = 'v1.30.4'
    VCLUSTER_VERSION = 'v0.37.4'
  }

  options {
    timeout(time: 20, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '30'))
  }

  stages {
    stage('Vérifier') {
      steps {
        script {
          if (!params.VC_NAME?.trim()) {
            error('Le nom du vCluster est obligatoire (Build with Parameters).')
          }
          currentBuild.description = "vCluster ${params.VC_NAME} (${params.ENV_TYPE})"
        }
      }
    }

    stage('Outils') {
      steps {
        sh '''
          set -e
          apt-get update -qq && apt-get install -y -qq curl >/dev/null
          curl -sSLo /usr/local/bin/kubectl  "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"
          curl -sSLo /usr/local/bin/vcluster "https://github.com/loft-sh/vcluster/releases/download/${VCLUSTER_VERSION}/vcluster-linux-amd64"
          chmod +x /usr/local/bin/kubectl /usr/local/bin/vcluster
          pip install -q "ansible-core==2.17.*"
          kubectl version --client
          vcluster --version
          ansible-playbook --version | head -1
        '''
      }
    }

    stage('Créer le vCluster') {
      steps {
        sh '''
          set -e
          ansible-playbook create-vcluster.yml \
            -e vc_name="$VC_NAME" \
            -e env_type="$ENV_TYPE" \
            -e cp_replicas="$CP_REPLICAS" \
            -e cpu_request="$CPU_REQUEST" \
            -e cpu_max="$CPU_MAX" \
            -e ram_request_gi="$RAM_REQUEST_GI" \
            -e ram_max_gi="$RAM_MAX_GI" \
            -e storage_gi="$STORAGE_GI" \
            -e max_pods="$MAX_PODS" \
            -e k8s_version="$K8S_VERSION" \
            -e auto_confirm=true
        '''
      }
    }

    stage('Kubeconfig') {
      steps {
        sh '''
          set -e
          NS="vcluster-${VC_NAME}"
          PORT=$(kubectl -n "$NS" get svc "$VC_NAME" -o jsonpath='{.spec.ports[?(@.name=="https")].nodePort}')
          test -n "$PORT" || { echo "Le service du vCluster n'est pas en NodePort"; exit 1; }
          vcluster connect "$VC_NAME" -n "$NS" --print --server="https://192.168.1.53:${PORT}" > "clusters/kubeconfig-${VC_NAME}.yaml"
          KUBECONFIG="clusters/kubeconfig-${VC_NAME}.yaml" kubectl get namespaces
          echo "Kubeconfig prêt : https://192.168.1.53:${PORT}"
        '''
      }
    }
  }

  post {
    always {
      archiveArtifacts artifacts: 'clusters/*.yaml', excludes: 'clusters/kubeconfig-*', allowEmptyArchive: true
    }
    success {
      archiveArtifacts artifacts: 'clusters/kubeconfig-*.yaml'
    }
  }
}
