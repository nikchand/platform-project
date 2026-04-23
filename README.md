# 🚀 Kubernetes + Jenkins CI/CD Project

This project demonstrates a complete end-to-end CI/CD pipeline using:

- Kubernetes (kubeadm cluster)
- Jenkins (running in Docker)
- Helm (for application deployment)
- GitHub (source control)
- Multibranch pipeline (branch-based deployments)

---

# 📌 Architecture Overview


GitHub Repo
↓
Jenkins (Docker on EC2)
↓
kubectl + Helm
↓
Kubernetes Cluster (Master + Workers)
↓
Namespaces + Applications (NGINX, Redis)


---

# 🖥️ Infrastructure Setup

## EC2 Instances

| Role        | Instance Type |
|------------|--------------|
| Master      | t3.medium    |
| Worker 1    | t3.medium     |
| Worker 2    | t3.medium     |
| Jenkins EC2 | t3.medium     |

---

# 🔧 Tools Used

- Kubernetes (kubeadm)
- Docker
- Jenkins
- Helm
- Git
- kubectl

---

# 📁 Project Structure

```bash
platform-project/
├── Jenkinsfile
├── manifests/
│   └── namespaces.yaml
└── envs/
    └── dev/
        ├── values-nginx.yaml
        └── values-redis.yaml
📄 Configuration Files
1. Namespaces

manifests/namespaces.yaml

apiVersion: v1
kind: Namespace
metadata:
  name: nginx-app
---
apiVersion: v1
kind: Namespace
metadata:
  name: redis
---
apiVersion: v1
kind: Namespace
metadata:
  name: monitoring
2. NGINX Values

envs/dev/values-nginx.yaml

replicaCount: 2

service:
  type: ClusterIP

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 200m
    memory: 256Mi
3. Redis Values

envs/dev/values-redis.yaml

architecture: standalone

auth:
  enabled: false

master:
  persistence:
    enabled: false
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 200m
      memory: 256Mi
⚙️ Jenkins Pipeline

Jenkinsfile

pipeline {
    agent any

    stages {
        stage('Check Tools') {
            steps {
                sh 'kubectl version --client'
                sh 'helm version'
            }
        }

        stage('Create Namespaces') {
            steps {
                sh 'kubectl apply -f manifests/namespaces.yaml'
            }
        }

        stage('Add Helm Repo') {
            steps {
                sh 'helm repo add bitnami https://charts.bitnami.com/bitnami || true'
                sh 'helm repo update'
            }
        }

        stage('Deploy NGINX') {
            steps {
                sh '''
                helm upgrade --install nginx-app bitnami/nginx \
                  -n nginx-app \
                  -f envs/dev/values-nginx.yaml \
                  --create-namespace
                '''
            }
        }

        stage('Deploy Redis') {
            steps {
                sh '''
                helm upgrade --install redis bitnami/redis \
                  -n redis \
                  -f envs/dev/values-redis.yaml \
                  --create-namespace
                '''
            }
        }

        stage('Verify') {
            steps {
                sh 'kubectl get ns'
                sh 'kubectl get pods -A'
                sh 'helm list -A'
            }
        }
    }
}
🧪 Manual Testing Steps

Run on Jenkins EC2:

kubectl apply -f manifests/namespaces.yaml

helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

helm upgrade --install nginx-app bitnami/nginx \
  -n nginx-app \
  -f envs/dev/values-nginx.yaml \
  --create-namespace

helm upgrade --install redis bitnami/redis \
  -n redis \
  -f envs/dev/values-redis.yaml \
  --create-namespace

kubectl get pods -A
helm list -A
🔐 Jenkins Setup
Run Jenkins in Docker
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
Access Jenkins
http://<JENKINS-EC2-IP>:8080
Get Admin Password
docker logs jenkins
🔄 Multibranch Pipeline Setup
Jenkins → New Item
Select Multibranch Pipeline
Add GitHub repository
Click Scan Repository Now
🔁 CI/CD Flow
Step 1: Push Code
git add .
git commit -m "initial setup"
git push origin main
Step 2: Jenkins Detects Branch
Jenkins scans repo
Detects main branch
Runs pipeline automatically
Step 3: Deployment Happens
Namespaces created
NGINX deployed
Redis deployed
🔁 Branch-Based Deployment (Real Workflow)
Create feature branch
git checkout -b feature/nginx-scale
Change replicas
replicaCount: 3
Push branch
git add .
git commit -m "scale nginx to 3"
git push origin feature/nginx-scale
Jenkins Behavior
Detects new branch
Creates new pipeline job
Runs deployment
Verify
kubectl get pods -n nginx-app

Expected:

3 pods running
📊 Verification Commands
kubectl get pods -A
kubectl get svc -A
helm list -A
helm history nginx-app -n nginx-app
🚨 Common Issues
Redis Pod Pending

Reason:

No StorageClass / PVC issue

Fix:

persistence:
  enabled: false
Jenkins Not Opening
Use http://, not https://
Open port 8080 in Security Group
Git Push Error
Use GitHub PAT instead of password
Or configure SSH key
🧠 Key Learnings
Helm upgrade --install handles both install and update
Jenkins Multibranch auto-detects branches
Kubernetes needs storage for Stateful apps
CI/CD should be tested manually before automation
Branch-based deployments are industry standard
🚀 Future Enhancements
Add Ingress controller
Add Monitoring (Prometheus + Grafana)
Add Cert-Manager
Add Consul service mesh
Add ELK stack
Add multi-environment (dev/stage/prod)
🎯 Conclusion

This project demonstrates:

Real-world CI/CD pipeline
Kubernetes application deployment
Branch-based automation
Infrastructure + application integration
📌 Author

Built as part of Kubernetes + DevOps hands-on learning.


---

# 🚀 What you should do now

1. Create file:

```bash
vi README.md
Paste everything above
Save
Push:
git add README.md
git commit -m "added project README"
git push origin main
