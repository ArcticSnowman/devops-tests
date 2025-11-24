# Kubernetes Pod States Demo

This demo creates multiple deployments that simulate pods in different states:

## Pod States Simulated

### 1. **Running Pods** (`running-pods`)
- **Replicas**: 3
- **Container**: nginx:alpine
- **State**: Running normally with healthy configuration

### 2. **CrashLoopBackOff Pods** (`crashloop-pods`)
- **Replicas**: 2
- **Container**: busybox with exit 1 command
- **State**: Continuously crashes and restarts

### 3. **CrashLoopBackOff Pods** (`crashloop-invalid-cmd`)
- **Replicas**: 2
- **Container**: alpine with invalid command
- **State**: Fails to start due to non-existent command

### 4. **Pending Pods** (`pending-pods`)
- **Replicas**: 2
- **Container**: nginx with unrealistic resource requirements (500Gi RAM, 1000 CPUs)
- **State**: Cannot be scheduled due to insufficient cluster resources

### 5. **Pending Pods** (`pending-pods-nodesel`)
- **Replicas**: 2
- **Container**: nginx with non-existent node selector
- **State**: Cannot be scheduled as no node matches the selector

## Usage

### Apply the deployments:
```bash
kubectl apply -f k8s-pod-states-demo.yaml
```

### Check pod status:
```bash
# View all pods with their status
kubectl get pods

# Watch pods in real-time
kubectl get pods -w

# Filter by specific deployment
kubectl get pods -l app=running-demo
kubectl get pods -l app=crashloop-demo
kubectl get pods -l app=pending-demo
```

### Describe pods for more details:
```bash
# Describe a specific pod to see events and reasons
kubectl describe pod <pod-name>

# View logs from crashing pods
kubectl logs <crashloop-pod-name>
```

### View deployment status:
```bash
kubectl get deployments
kubectl describe deployment running-pods
kubectl describe deployment crashloop-pods
kubectl describe deployment pending-pods
```

### Clean up:
```bash
kubectl delete -f k8s-pod-states-demo.yaml
```

## Expected Results

After applying the manifest, you should see:

- **3 pods** in `Running` state (from `running-pods`)
- **4 pods** in `CrashLoopBackOff` state (2 from `crashloop-pods` + 2 from `crashloop-invalid-cmd`)
- **4 pods** in `Pending` state (2 from `pending-pods` + 2 from `pending-pods-nodesel`)

## Troubleshooting Commands

```bash
# Check events across all namespaces
kubectl get events --sort-by='.lastTimestamp'

# View specific deployment events
kubectl get events --field-selector involvedObject.name=<deployment-name>

# Check resource usage
kubectl top nodes
kubectl top pods
```
