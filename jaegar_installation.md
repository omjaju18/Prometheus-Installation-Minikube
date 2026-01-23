# 🚀 Jaeger Tracing on Minikube (Helm Installation – All in One)

This guide explains how to deploy **Jaeger (All-in-One)** on **Minikube using Helm**, and includes a **sample app** to generate distributed traces.

✔ 100% Free
✔ Local Minikube
✔ No Elastic Cloud or external downloads

---

## 📌 Prerequisites

* Minikube
* kubectl
* Helm v3+
* Minimum **4 GB RAM** for Minikube

Start Minikube:

```bash
minikube start --cpus=4 --memory=4096
```

---

## 🧱 Architecture Overview

```
User Requests
      ↓
Sample App (HotROD)
      ↓
Jaeger Agent (sidecar / DaemonSet)
      ↓
Jaeger Collector
      ↓
In-Memory Storage
      ↓
Jaeger UI
```

---

## 1️⃣ Create Namespace

```bash
kubectl create namespace observability
```

---

## 2️⃣ Add Helm Repository

```bash
helm repo add jaegertracing https://jaegertracing.github.io/helm-charts
helm repo update
```

---

## 3️⃣ Install Jaeger (All-in-One, Memory Storage)

```bash
helm install jaeger jaegertracing/jaeger \
  --namespace observability \
  --set allInOne.enabled=true \
  --set storage.type=memory
```

Verify pods:

```bash
kubectl get pods -n observability
```

Expected:

```
jaeger-xxxxxxx   1/1   Running
```

---

## 4️⃣ Access Jaeger UI

Port-forward Jaeger Query service:

```bash
kubectl port-forward svc/jaeger-query 16686:16686 -n observability
```

Open browser:

```
http://localhost:16686
```

---

## 5️⃣ Deploy Sample App (HotROD-like Trace Generator)

Create file: `sample-trace-app.yaml`

### 📄 `sample-trace-app.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-trace-app       # Name of the deployment
  namespace: observability     # Namespace where it will run
spec:
  replicas: 1                  # Number of pods to run
  selector:
    matchLabels:
      app: sample-trace-app    # Selects pods with this label
  template:
    metadata:
      labels:
        app: sample-trace-app  # Label applied to pods for selection
    spec:
      containers:
        - name: hotrod
          image: jaegertracing/example-hotrod:latest  # HotROD sample app
          ports:
            - containerPort: 8080  # Container exposes HTTP on port 8080
          env:
            - name: OTEL_EXPORTER_OTLP_ENDPOINT
              value: "http://jaeger-collector.observability.svc.cluster.local:4318"
              # Tells HotROD where to send traces (OTLP HTTP endpoint of Jaeger)
            - name: OTEL_SERVICE_NAME
              value: "hotrod"
              # The name of the service as it will appear in Jaeger UI
---
apiVersion: v1
kind: Service
metadata:
  name: sample-trace-app       # Service name to expose HotROD pods
  namespace: observability
spec:
  selector:
    app: sample-trace-app      # Selects pods with this label
  ports:
    - name: http
      port: 80                 # Exposed port of the service
      targetPort: 8080         # Maps service port 80 → container port 8080

```

Apply:

```bash
kubectl apply -f sample-trace-app.yaml
```

Verify:

```bash
kubectl get pods -n observability
```

---

## 6️⃣ Access Sample App

Port-forward:

```bash
kubectl port-forward svc/sample-trace-app 8080:80 -n observability
```

Open browser:

```
http://localhost:8080
```

Click around → generates traces.

---

## 7️⃣ View Traces in Jaeger UI

1. Open Jaeger UI: `http://localhost:16686`
2. Select service: `hotrod`
3. Click **Find Traces**

You will see:

* Parent/child spans
* Latency per service
* Trace timeline

---

## 🧠 How Tracing Works (Simple)

```
User Request
      ↓
Sample App (HotROD)
      ↓
Jaeger Agent
      ↓
Jaeger Collector
      ↓
In-Memory Storage
      ↓
Jaeger UI
```

---

## 🧠 Interview One-Liners ⭐

* Jaeger All-in-One mode is **lightweight and ideal for local Minikube**
* **OTEL_EXPORTER_OTLP_ENDPOINT** allows the app to send spans to Jaeger
* In production, **persistent storage** (Elasticsearch/Cassandra) is recommended

---

## 🧹 Cleanup (Optional)

```bash
kubectl delete -f sample-trace-app.yaml
helm uninstall jaeger -n observability
kubectl delete namespace observability
```

---

## ✅ Summary

| Component           | Purpose                      |
| ------------------- | ---------------------------- |
| Sample App (HotROD) | Generates distributed traces |
| Jaeger Agent        | Collects spans from app      |
| Jaeger Collector    | Aggregates spans             |
| Jaeger UI           | Visualizes traces            |
| In-Memory Storage   | Stores traces temporarily    |

---
