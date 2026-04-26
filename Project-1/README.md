# 🚀 Kubernetes Deployment using Minikube

## 📌 Project Overview

This project demonstrates how to deploy a Python-based application on a Kubernetes cluster using Minikube. It covers the complete lifecycle including deployment, exposure, scaling, monitoring, and cleanup.

---

## 🧠 Objectives

* Understand Kubernetes core components (Pod, Deployment, Service)
* Deploy a containerized application
* Expose application to external users
* Scale application dynamically
* Monitor resource usage
* Clean up resources

---

## 🏗️ Architecture

```
User (Browser)
      │
      ▼
Service (NodePort)
      │
 ┌────┼────┐
 ▼    ▼    ▼
Pod  Pod  Pod
 │    │    │
Container (Python App)

      ▲
      │
 Deployment
```

---

## ⚙️ Prerequisites

* Docker installed
* Minikube installed
* kubectl CLI installed

---

## 🚀 Step 1: Start Minikube Cluster

```bash
minikube start
```

---

## 📦 Step 2: Create Deployment

```bash
kubectl create deployment hello-pod --image=ckr123/python-app-podname --port=8080
```

---

## 🔍 Step 3: Verify Deployment

```bash
kubectl get deployments
kubectl get pods
```

---

## 📜 Step 4: View Logs

```bash
kubectl logs <pod-name>
```

---

## 🌐 Step 5: Expose Application

```bash
kubectl expose deployment hello-pod --type=NodePort --port=8080
```

---

## 🌍 Step 6: Access Application

```bash
minikube service hello-pod
```

---

## 📈 Step 7: Scale Application

```bash
kubectl scale deployment hello-pod --replicas=5
```

---

## 📊 Step 8: Enable Monitoring

```bash
minikube addons enable metrics-server
kubectl top pods
```

---

## 🧹 Step 9: Cleanup Resources

```bash
kubectl delete service hello-pod
kubectl delete deployment hello-pod
minikube stop
```

---

## 🔥 Key Concepts Learned

* **Pod** → Smallest unit running containers
* **Deployment** → Manages Pods (scaling, updates)
* **Service** → Exposes Pods & load balances

---

## 🎯 Key Takeaways

* Automated deployment using Kubernetes
* High availability using scaling
* Easy exposure using Services
* Monitoring with metrics-server

---

## 👨‍💻 Author

**Gaurav Kumbhar**
🔗 GitHub: https://github.com/madmaxdevops

---

## ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub!
