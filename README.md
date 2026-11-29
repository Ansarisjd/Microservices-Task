# Kubernetes Microservices Deployment with Minikube & NGINX Ingress

This repository contains the setup, Dockerization, Kubernetes manifests, and NGINX Ingress configuration for deploying a multi-service Node.js application (`user-service`, `product-service`, `order-service`, and `gateway-service`) on an AWS EC2 instance using Minikube.

---

## 📋 Architecture Overview

| Service | Container Port | Kubernetes Service | Replicas | Ingress Path |
| :--- | :---: | :---: | :---: | :--- |
| **user-service** | `3000` | `ClusterIP` (`3000`) | 2 | `/api/users` |
| **product-service** | `3001` | `ClusterIP` (`3001`) | 2 | `/api/products` |
| **order-service** | `3002` | `ClusterIP` (`3002`) | 1 | `/api/orders` |
| **gateway-service** | `3003` | `ClusterIP` (`3003`) | 2 | `/` |

---

## Part 1: EC2 Environment & Tool Installation

### 1. Connect to EC2 & Install Docker
Connect to your Amazon Linux EC2 instance via SSH/PuTTY and install Docker:

```bash
sudo dnf install docker -y
sudo systemctl enable docker
sudo systemctl start docker

# Add ec2-user to the docker group and apply changes
sudo usermod -aG docker ec2-user
newgrp docker

# Verify installation
docker --version
```

### 2. Install Minikube
Download and install the latest Minikube binary:

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
```
![Download Minikube](screenshots/image1.png)

```bash
sudo install minikube-linux-amd64 /usr/local/bin/minikube
rm minikube-linux-amd64

# Verify version
minikube version
```
![Minikube Version](screenshots/image2.png)

### 3. Install `kubectl`
Download the latest stable release of `kubectl` and verify it:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```
![Download kubectl](screenshots/image3.png)

```bash
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# Verify version
kubectl version --client
```
![kubectl Version](screenshots/image4.png)

### 4. Start Minikube & Install Git
Start the cluster using the Docker driver and install Git:

```bash
minikube start --driver=docker
minikube status
```
![Minikube Status](screenshots/image5.png)

```bash
kubectl get nodes
kubectl get pods -A
```
![Nodes and System Pods](screenshots/image6.png)

```bash
sudo dnf install git -y
```

---

## Part 2: Namespace & Application Setup

### 1. Create and Configure the `microservices` Namespace
Create a dedicated namespace and set it as the active context:

```bash
kubectl create namespace microservices
```
![Create Namespace](screenshots/image7.png)

```bash
kubectl get namespaces
```
![Get Namespaces](screenshots/image8.png)

```bash
kubectl config set-context --current --namespace=microservices
```
![Set Namespace Context](screenshots/image9.png)

```bash
kubectl config view --minify | grep namespace
```
![Verify Namespace Context](screenshots/image10.png)

### 2. Quick Environment Check
Run the following commands to verify your environment state:

```bash
docker --version
minikube status
minikube profile list
docker images
```

### 3. Clone Repository & Create Dockerfiles
Clone the source code repository and generate a `Dockerfile` for each microservice:

```bash
git clone https://github.com/mohanDevOps-arch/Microservices-Task.git
cd Microservices-Task/Microservices

for service in user-service product-service order-service gateway-service
do
cat > $service/Dockerfile <<'EOF'
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY app.js .
EXPOSE 3000
CMD ["node", "app.js"]
EOF
done
```

```bash
find . -name Dockerfile
```

### 4. Build & Load Docker Images into Minikube
Point your shell to Minikube's Docker daemon, build all four service images, and load them into the cluster:

```bash
eval "$(minikube docker-env)"
docker ps
```

```bash
DOCKER_BUILDKIT=0 docker build -t product-service:v1 ./product-service
DOCKER_BUILDKIT=0 docker build -t order-service:v1 ./order-service
DOCKER_BUILDKIT=0 docker build -t gateway-service:v1 ./gateway-service
DOCKER_BUILDKIT=0 docker build -t user-service:v1 ./user-service

docker images
```

```bash
minikube image load user-service:v1
minikube image load product-service:v1
minikube image load order-service:v1
minikube image load gateway-service:v1

minikube image ls
```

---

## Part 3: Kubernetes Deployments & Services

Create the project directories for your manifests:

```bash
mkdir -p deployments services ingress screenshots
```

### 1. Deployment Manifests (`deployments/`)

<details>
<summary><strong>deployments/user-deployment.yaml</strong></summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: microservices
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
          image: user-service:v1
          imagePullPolicy: Never
          ports:
            - containerPort: 3000
          env:
            - name: PORT
              value: "3000"
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 10
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
```
</details>

<details>
<summary><strong>deployments/product-deployment.yaml</strong></summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
  namespace: microservices
spec:
  replicas: 2
  selector:
    matchLabels:
      app: product-service
  template:
    metadata:
      labels:
        app: product-service
    spec:
      containers:
        - name: product-service
          image: product-service:v1
          imagePullPolicy: Never
          ports:
            - containerPort: 3001
          env:
            - name: PORT
              value: "3001"
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: 3001
            initialDelaySeconds: 10
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health
              port: 3001
            initialDelaySeconds: 5
            periodSeconds: 5
```
</details>

<details>
<summary><strong>deployments/order-deployment.yaml</strong></summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: microservices
spec:
  replicas: 1
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: order-service:v1
          imagePullPolicy: Never
          ports:
            - containerPort: 3002
          env:
            - name: PORT
              value: "3002"
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: 3002
            initialDelaySeconds: 10
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health
              port: 3002
            initialDelaySeconds: 5
            periodSeconds: 5
```
</details>

<details>
<summary><strong>deployments/gateway-deployment.yaml</strong></summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gateway-service
  namespace: microservices
spec:
  replicas: 2
  selector:
    matchLabels:
      app: gateway-service
  template:
    metadata:
      labels:
        app: gateway-service
    spec:
      containers:
        - name: gateway-service
          image: gateway-service:v1
          imagePullPolicy: Never
          ports:
            - containerPort: 3003
          env:
            - name: PORT
              value: "3003"
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          livenessProbe:
            httpGet:
              path: /health
              port: 3003
            initialDelaySeconds: 10
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health
              port: 3003
            initialDelaySeconds: 5
            periodSeconds: 5
```
</details>

### 2. Service Manifests (`services/`)

<details>
<summary><strong>services/services.yaml</strong></summary>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service
  namespace: microservices
spec:
  type: ClusterIP
  selector:
    app: user-service
  ports:
    - protocol: TCP
      port: 3000
      targetPort: 3000
---
apiVersion: v1
kind: Service
metadata:
  name: product-service
  namespace: microservices
spec:
  type: ClusterIP
  selector:
    app: product-service
  ports:
    - protocol: TCP
      port: 3001
      targetPort: 3001
---
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: microservices
spec:
  type: ClusterIP
  selector:
    app: order-service
  ports:
    - protocol: TCP
      port: 3002
      targetPort: 3002
---
apiVersion: v1
kind: Service
metadata:
  name: gateway-service
  namespace: microservices
spec:
  type: ClusterIP
  selector:
    app: gateway-service
  ports:
    - protocol: TCP
      port: 3003
      targetPort: 3003
```
</details>

### 3. Apply Manifests & Validate Networking

```bash
find deployments services -type f | sort
kubectl create namespace microservices --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f deployments/
kubectl apply -f services/
```

Verify pods, services, and endpoints:

```bash
kubectl get pods -n microservices
kubectl get svc -n microservices -o wide
```

```bash
kubectl get endpoints -n microservices
```

Test internal connectivity using `port-forward` in a duplicate SSH session:

```bash
# Terminal 1
kubectl port-forward svc/gateway-service 3003:3003 -n microservices

# Terminal 2
curl -i http://localhost:3003
```

---

## Part 4: NGINX Ingress Setup

### 1. Enable Minikube Ingress Addon

```bash
minikube status
kubectl config current-context
minikube addons enable ingress
```

Wait for the NGINX Ingress controller pods to become ready and inspect the `NodePort`:

```bash
kubectl get pods -n ingress-nginx -w
kubectl get deployments -n ingress-nginx
```

```bash
minikube ip
kubectl get svc ingress-nginx-controller -n ingress-nginx
```

### 2. Create & Apply Ingress Resource (`ingress/ingress.yaml`)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: microservices-ingress
  namespace: microservices
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /api/users
            pathType: Prefix
            backend:
              service:
                name: user-service
                port:
                  number: 3000
          - path: /api/products
            pathType: Prefix
            backend:
              service:
                name: product-service
                port:
                  number: 3001
          - path: /api/orders
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 3002
          - path: /
            pathType: Prefix
            backend:
              service:
                name: gateway-service
                port:
                  number: 3003
```

Apply the Ingress manifest:

```bash
kubectl apply -f ingress/ingress.yaml
```

### 3. Test Ingress Endpoints

Using the Minikube IP (`192.168.49.2`) and the Ingress HTTP `NodePort` (`32073`), test each route inside the EC2 instance:

```bash
curl -i http://192.168.49.2:32073/api/users
curl -i http://192.168.49.2:32073/api/products
curl -i http://192.168.49.2:32073/api/orders
curl -i http://192.168.49.2:32073/health
```

---

## Part 5: Exposing Ingress Externally Outside EC2

Because Minikube runs inside a private Docker network (`192.168.49.2`), external traffic hitting the EC2 Public IP cannot reach it directly without a reverse proxy on the EC2 host:

1. Install NGINX on the Amazon Linux EC2 host:
   ```bash
   sudo dnf install nginx -y
   sudo systemctl enable --now nginx
   ```
2. Configure `/etc/nginx/conf.d/minikube-ingress.conf` to `proxy_pass` incoming HTTP traffic on port `80` to `http://192.168.49.2:32073`.
3. Open **Port 80 (HTTP)** in the EC2 instance's AWS Security Group inbound rules to access the endpoints externally via `http://<EC2-PUBLIC-IP>/api/users`.
