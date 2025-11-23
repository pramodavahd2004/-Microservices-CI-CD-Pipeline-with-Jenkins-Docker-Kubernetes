# 🚀 Microservices CI/CD Pipeline with Jenkins, Docker, Kubernetes

A complete end-to-end **DevOps project** implementing 3 microservices, CI/CD using Jenkins, Docker image build & push, and auto-deployment to Kubernetes.

---

# 📌 Project Overview

This project demonstrates a real-world DevOps pipeline:

* Build & package microservices using Docker
* Push images to Docker Hub
* Deploy to Kubernetes using Deployments, Services & Ingress
* Automated CI/CD pipeline using Jenkins
* Rolling updates on Kubernetes

---

# 🧱 Microservices

### **1️⃣ User Service (Node.js)**

* Endpoint: `/user`
* Port: **3000**

### **2️⃣ Product Service (Python Flask)**

* Endpoint: `/product`
* Port: **5000**

### **3️⃣ Frontend (Nginx)**

* Static HTML website

---

# 🏗️ Architecture Diagram

```mermaid
graph TD;
A[User] --> B[Ingress Controller]
B --> C[User Service - NodeJS]
B --> D[Product Service - Flask]
B --> E[Frontend - Nginx]
C -->|Deployments| F[Kubernetes Cluster]
D -->|Deployments| F
E -->|Deployments| F
```

---

# 🔄 CI/CD Pipeline Flow

```mermaid
graph LR;
A[Developer Push Code] --> B[Jenkins Pipeline]
B --> C[Build Docker Images]
C --> D[Push to Docker Hub]
D --> E[Trigger Kubernetes Deployment]
E --> F[Rolling Update on K8s]
F --> G[Application Live]
```

---

# 📂 Project Folder Structure

```
microservices-app/
│── user-service/
│   ├── index.js
│   ├── package.json
│   ├── Dockerfile
│
│── product-service/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│
│── frontend/
│   ├── index.html
│   ├── Dockerfile
│
│── k8s/
│   ├── user-deploy.yaml
│   ├── user-service.yaml
│   ├── product-deploy.yaml
│   ├── product-service.yaml
│   ├── frontend-deploy.yaml
│   ├── frontend-service.yaml
│   ├── ingress.yaml
│
│── Jenkinsfile
│── README.md
```

---

# ⚙️ Jenkins Declarative Pipeline

```groovy
pipeline {
    agent any
    environment {
        DOCKERHUB_CREDENTIALS = 'dockerhub-creds'
        USER_IMAGE = 'your-dockerhub/user-service'
        PRODUCT_IMAGE = 'your-dockerhub/product-service'
        FRONTEND_IMAGE = 'your-dockerhub/frontend'
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/your/repo.git'
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker build -t $USER_IMAGE:latest user-service/'
                sh 'docker build -t $PRODUCT_IMAGE:latest product-service/'
                sh 'docker build -t $FRONTEND_IMAGE:latest frontend/'
            }
        }

        stage('Push Images') {
            steps {
                withCredentials([usernamePassword(credentialsId: DOCKERHUB_CREDENTIALS, usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh 'echo "$PASS" | docker login -u "$USER" --password-stdin'
                    sh 'docker push $USER_IMAGE:latest'
                    sh 'docker push $PRODUCT_IMAGE:latest'
                    sh 'docker push $FRONTEND_IMAGE:latest'
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f k8s/'
            }
        }
    }
}
```

---

# ☸️ Kubernetes YAML Example

### **User Service Deployment**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
      - name: user-service
        image: your-dockerhub/user-service:latest
        ports:
        - containerPort: 3000
```

---

# 🌐 Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: microservices-ingress
spec:
  rules:
  - http:
      paths:
      - path: /user
        pathType: Prefix
        backend:
          service:
            name: user-service
            port:
              number: 3000
      - path: /product
        pathType: Prefix
        backend:
          service:
            name: product-service
            port:
              number: 5000
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
```

---

# 🚀 How to Run

### **1. Build images locally**

```
docker build -t user-service:latest user-service/
docker build -t product-service:latest product-service/
docker build -t frontend:latest frontend/
```

### **2. Push to Docker Hub**

```
docker push your-dockerhub/user-service
```

### **3. Deploy to Kubernetes**

```
kubectl apply -f k8s/
```

---

# 🏁 Final Output

* `http://<IP>/` → Frontend
* `http://<IP>/user` → User Service
* `http://<IP>/product` → Product Service

---

# ⭐ Why This Project is Perfect for DevOps

* Shows full CI/CD automation
* Demonstrates Docker, Jenkins, Kubernetes hands-on
* Uses microservices (industry standard)
* Great for resume + interviews

---

### 📬 Need Docker Hub, Jenkinsfile, or Kubernetes folder templates?

Just tell me and I'll generate them! 🚀
