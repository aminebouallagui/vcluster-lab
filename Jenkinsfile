// Création d'un vCluster.
// Valeurs lues dans un fichier .properties du dépôt ; chaque champ rempli dans
// « Build with Parameters » remplace la valeur du fichier pour ce build.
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
    string(name: 'CONFIG_FILE',    defaultValue: 'config/vcluster.properties', description: 'Fichier de configuration (chemin dans le dépôt)')
    string(name: 'VC_NAME',        defaultValue: '', description: 'Vide = valeur du fichier. Nom du vCluster (minuscules, chiffres, tirets)')
    choice(name: 'ENV_TYPE',       choices: ['', 'dev', 'prod'], description: 'Vide = valeur du fichier. dev = 1 réplica, prod = 3 réplicas')
    choice(name: 'CP_REPLICAS',    choices: ['', '1', '3'],      description: 'Vide = valeur du fichier. 3 = haute disponibilité')
    string(name: 'CPU_REQUEST',    defaultValue: '', description: 'Vide = valeur du fichier. CPU garanti (cœurs)')
    string(name: 'CPU_MAX',        defaultValue: '', description: 'Vide = valeur du fichier. CPU maximum (cœurs)')
    string(name: 'RAM_REQUEST_GI', defaultValue: '', description: 'Vide = valeur du fichier. RAM garantie (Gi)')
    string(name: 'RAM_MAX_GI',     defaultValue: '', description: 'Vide = valeur du fichier. RAM maximum (Gi)')
    string(name: 'STORAGE_GI',     defaultValue: '', description: 'Vide = valeur du fichier. Stockage total (Gi)')
    string(name: 'MAX_PODS',       defaultValue: '', description: 'Vide = valeur du fichier. Nombre maximum de pods')
    string(name: 'K8S_VERSION',    defaultValue: '', description: 'Vide = valeur du fichier. Version Kubernetes')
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
    stage('Configuration') {
      steps {
        script {
          def cles = ['VC_NAME', 'ENV_TYPE', 'CP_REPLICAS', 'CPU_REQUEST', 'CPU_MAX',
                      'RAM_REQUEST_GI', 'RAM_MAX_GI', 'STORAGE_GI', 'MAX_PODS', 'K8S_VERSION']
          def config = params.CONFIG_FILE?.trim() ?: 'config/vcluster.properties'
          if (!fileExists(config)) {
            error("Fichier de configuration introuvable dans le dépôt : ${config}")
          }

          // lecture du fichier : lignes « CLE=valeur », commentaires # ignorés
          def fichier = [:]
          readFile(config).tokenize('\n').each { ligne ->
            def l = ligne.trim()
            if (l && !l.startsWith('#') && l.contains('=')) {
              def i = l.indexOf('=')
              fichier[l.substring(0, i).trim()] = l.substring(i + 1).trim()
            }
          }

          // fusion : le formulaire l'emporte, sinon le fichier
          def lignes = []
          def resume = []
          cles.each { k ->
            def v = params[k]?.toString()?.trim()
            def source = 'formulaire'
            if (!v) { v = fichier[k]; source = config }
            if (!v) { error("Valeur manquante pour ${k} (ni dans le formulaire, ni dans ${config})") }
            if (!v.matches('[A-Za-z0-9._-]+')) { error("Valeur invalide pour ${k} : '${v}'") }
            lignes << "export ${k}='${v}'"
            resume << "  ${k} = ${v}   (${source})"
          }
          writeFile file: 'clusters/build.env', text: lignes.join('\n') + '\n'
          echo "Configuration retenue :\n" + resume.join('\n')
          currentBuild.description = "vCluster ${lignes[0].tokenize('=')[1].replace("'", '')}"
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
          . clusters/build.env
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
          . clusters/build.env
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
      archiveArtifacts artifacts: 'clusters/*.yaml, clusters/build.env', excludes: 'clusters/kubeconfig-*', allowEmptyArchive: true
    }
    success {
      archiveArtifacts artifacts: 'clusters/kubeconfig-*.yaml'
    }
  }
}
