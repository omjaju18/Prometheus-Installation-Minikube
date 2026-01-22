# Prometheus, Grafana, and Alertmanager Installation on Minikube

## Overview

This guide explains step-by-step how to install **Prometheus**, **Grafana**, and **Alertmanager** on **Minikube** using Helm. The setup includes scraping Kubernetes metrics and visualizing them with Grafana dashboards.

---

## Prerequisites

* Minikube installed
* kubectl installed
* Helm installed
* Minimum 2 CPU cores and 4GB RAM for Minikube

---

## Step 1: Start Minikube

```bash
minikube start --cpus=2 --memory=4096
kubectl get nodes
```

---

## Step 2: Install Helm (if not installed)

```bash
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash
helm version
```

---

## Step 3: Add Prometheus Helm Repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

---

## Step 4: Install kube-prometheus-stack

```bash
helm install prometheus prometheus-community/kube-prometheus-stack
```

This installs:

* Prometheus Server
* Alertmanager
* Grafana
* Node Exporter
* kube-state-metrics

---

## Step 5: Verify Pods

```bash
kubectl get pods -n default
```

Expected pods include:

* prometheus-*
* alertmanager-*
* grafana-*

---

## Step 6: Access Grafana

```bash
kubectl get pods | grep grafana
kubectl port-forward <grafana-pod-name> 3000:3000
```

Open in browser: [http://localhost:3000](http://localhost:3000)

* Username: admin
* Password: prom-operator

---

## Step 7: Access Prometheus

```bash
kubectl port-forward svc/prometheus-kube-prometheus-prometheus 9090:9090
```

Open in browser: [http://localhost:9090](http://localhost:9090)

---

## Step 8: Access Alertmanager

```bash
kubectl port-forward svc/prometheus-kube-prometheus-alertmanager 9093:9093
```

Open in browser: [http://localhost:9093](http://localhost:9093)

---

## Step 9: Verify Metrics

* Prometheus → Check `Targets` page to ensure all targets are UP
* Grafana → Explore pre-installed dashboards
* Alertmanager → Configure alert rules

---

## Step 10: Optional – Scrape Custom Application Metrics

Create a `ServiceMonitor` YAML:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: myapp-monitor
  labels:
    release: prometheus
spec:
  selector:
    matchLabels:
      app: myapp
  endpoints:
    - port: http
      interval: 15s
```

Apply the file:

```bash
kubectl apply -f service-monitor.yaml
```

---

## References

* [Prometheus Helm Charts](https://prometheus-community.github.io/helm-charts)
* [Grafana Documentation](https://grafana.com/docs/)
* [Prometheus Official Documentation](https://prometheus.io/docs/)
* [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
