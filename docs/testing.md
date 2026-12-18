# Testing & Validation Process

This repository validates the MetalLB Helm chart through static IaC checks, offline Helm template inspection, and live Kubernetes cluster verification.

---

## 1. Static Checks (`hk`, Helm Lint & Trivy)

Run all linters, secret scans, Helm lint, and Trivy IaC misconfiguration checks locally:

```sh
mise run helm-d
mise run hk
mise run trivy-config
```

---

## 2. Offline Template Verification

Render both the base MetalLB installation and the full L2 configuration to verify DHI images, security contexts, and CRDs before touching a cluster:

```sh
# Render default manifests
mise run helm-t

# Render with namespace PSA labels and L2 IPAddressPool/L2Advertisement enabled
helm template metallb deploy/helm/ \
  --namespace metallb-system \
  --set namespace.create=true \
  --set config.enabled=true > rendered.yaml
```

Verify that only DHI images are referenced and FRR is disabled:

```sh
grep "image:" rendered.yaml
# Expected:
#   image: dhi.io/metallb-speaker:0.16.2-debian13
#   image: dhi.io/metallb-controller:0.16.2-debian13
```

---

## 3. Live Cluster Verification

### Verify Namespace PSA Labels

```sh
kubectl get ns metallb-system --show-labels
# Expected:
# pod-security.kubernetes.io/enforce=privileged

kubectl get ns default --show-labels
# Application namespaces remain:
# pod-security.kubernetes.io/enforce=restricted
```

### Verify MetalLB Pods & L2 Resources

```sh
kubectl -n metallb-system get pods -o wide
kubectl -n metallb-system get ipaddresspools,l2advertisements
```

### Verify a `LoadBalancer` Service in a `restricted` Namespace

Deploy a `restricted`-compliant test service in a `restricted` namespace and confirm MetalLB assigns an external IP from your `IPAddressPool`:

```sh
kubectl apply -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: metallb-test
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: metallb-test
  template:
    metadata:
      labels:
        app: metallb-test
    spec:
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: nginx
          image: dhi.io/nginx:1.30.9-debian13
          ports:
            - containerPort: 8080
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp
            - name: cache
              mountPath: /var/cache/nginx
      volumes:
        - name: tmp
          emptyDir: {}
        - name: cache
          emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: metallb-test
  namespace: default
spec:
  type: LoadBalancer
  selector:
    app: metallb-test
  ports:
    - port: 80
      targetPort: 8080
EOF

kubectl get svc metallb-test -w
```

Once `EXTERNAL-IP` is populated from your homelab pool, test connectivity from another host on your LAN:

```sh
curl -I http://<EXTERNAL-IP>
```

Clean up the test workload when finished:

```sh
kubectl delete deployment metallb-test && kubectl delete service metallb-test
```
