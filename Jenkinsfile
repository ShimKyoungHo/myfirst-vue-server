pipeline {
  agent any

  environment {
    // === 사용자 수정 영역 ===
    GIT_URL                = 'https://github.com/ShimKyoungHo/myfirst-vue-server.git'
    GIT_BRANCH             = 'main'            // 또는 main
    GIT_ID                 = 'skala-github-id'   // GitHub PAT credential ID
    IMAGE_NAME             = 'sk076-myfirst-vue-server'    
    // =======================
    IMAGE_TAG              = '1.0.0'    
    IMAGE_REGISTRY_URL     = 'amdp-registry.skala-ai.com'
    IMAGE_REGISTRY_PROJECT = 'skala25a'

    DOCKER_CREDENTIAL_ID   = 'skala-image-registry-id'  // Harbor 인증 정보 ID
    K8S_NAMESPACE          = 'skala-practice'
  }

  options {
    disableConcurrentBuilds()
    timestamps()
  }

  stages {
    stage('Clone Repository') {
      steps {
        echo 'Clone Repository'
        git branch: "${GIT_BRANCH}", url: "${GIT_URL}", credentialsId: "${GIT_ID}"
        sh 'ls -al'
      }
    }

    stage('Install deps (Vue)') {
      steps {
        sh '''
          set -eux
          node -v
          npm -v

          export npm_config_platform=linux
          export npm_config_arch=x64

          if [ -f package-lock.json ]; then
            echo "[npm] lockfile 존재 -> npm ci 시도"
            if ! npm ci --no-audit --no-fund; then
              echo "[npm] npm ci 실패: lockfile 불일치. install로 보정"
              rm -rf node_modules
              npm install --no-audit --no-fund
            fi
          else
            echo "[npm] lockfile 없음 -> npm install"
            npm install --no-audit --no-fund
          fi
        '''
      }
    }

    stage('Build with Node.js') {
      steps {
        echo 'Build with Node.js (Vue)'
        sh '''
          set -eux
          node -v
          npm -v
          npm run build
          ls -al
          ls -al dist || true
        '''
        archiveArtifacts artifacts: 'dist/**', fingerprint: true, onlyIfSuccessful: true
      }
    }



    // 태그/이미지 경로 계산 (메타)
    stage('Compute Image Meta') {
      steps {
        script {
          def hashcode = sh(script: "date +%s%N | sha256sum | cut -c1-12", returnStdout: true).trim()
          env.FINAL_IMAGE_TAG = "${IMAGE_TAG}-${hashcode}"
          env.IMAGE_REGISTRY  = "${env.IMAGE_REGISTRY_URL}/${env.IMAGE_REGISTRY_PROJECT}"
          env.REG_HOST        = env.IMAGE_REGISTRY_URL
          env.IMAGE_REF       = "${env.IMAGE_REGISTRY}/${IMAGE_NAME}:${env.FINAL_IMAGE_TAG}"

          echo "REG_HOST: ${env.REG_HOST}"
          echo "IMAGE_REF: ${env.IMAGE_REF}"
        }
      }
    }


    // 로그인/빌드/푸시/정리
    stage('Image Build & Push (docker)') {
        steps {
            script {
                docker.withRegistry("https://${IMAGE_REGISTRY}", "${DOCKER_CREDENTIAL_ID}") {
                    def appImage = docker.build("${IMAGE_REF}", "--platform=linux/amd64 .")
                    appImage.push()
                }
            }
        }
    }

    // k8s 리소스 파일(deploy.yaml) 수정 및 배포
    stage('Deploy to Kubernetes') {
      steps {
        sh '''
            set -eux
            test -f ./k8s/deploy.yaml

            echo "--- BEFORE ---"
            grep -n 'image:' ./k8s/deploy.yaml || true

            # IMAGE_REGISTRY/IMAGE_NAME 패턴의 태그를 FINAL_IMAGE_TAG 로 치환
            sed -Ei "s#(image:[[:space:]]*$IMAGE_REGISTRY/$IMAGE_NAME)[^[:space:]]+#\\1:$FINAL_IMAGE_TAG#" ./k8s/deploy.yaml

            echo "--- AFTER ---"
            grep -n 'image:' ./k8s/deploy.yaml || true

            kubectl apply -n ${K8S_NAMESPACE} -f ./k8s
            kubectl rollout status -n ${K8S_NAMESPACE} deployment/${IMAGE_NAME}
        '''
      }
    }

  }
}

