# Prometheus + Grafana Monitoring using kube prometheus-stack

---

## **Step 1: Create Namespace**

```bash
kubectl apply -f kube-prometheus-stack/namespaces.yaml
```

---

## **Step 2: Create StorageClass**

- Used by Prometheus & Grafana PVCs

```bash
kubectl apply -f kube-prometheus-stack/storageclass.yaml
```

---

## **Step 3: Install kube-prometheus stack via Helm**

```bash

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f kube-prometheus-stack/values.yaml

```

---

## **Step 4: Configure Alert Manager**

```bash
kubectl apply -f kube-prometheus-stack/alert-manager-config
```

---

## **Step 5: Apply the Promethus Alert Rules**

```bash
kubectl apply -f kube-prometheus-stack/alert-rules
```

---

## **Step 6: Apply ALB Ingress**

```bash
kubectl apply -f kube-prometheus-stack/ingress/

kubectl get ingress -n monitoring
```

---

## **Step 7: Apply the Service Monitors so that prometheus could discover the targets to be scraped**

```bash

kubectl apply -f node-app/

kubectl apply -f kube-prometheus-stack/service-monitor

```

---

## **Step 5: Verify Deployment**

```bash
kubectl get pods -n monitoring
kubectl get pvc -n monitoring
kubectl get ingress -n monitoring
```

---
