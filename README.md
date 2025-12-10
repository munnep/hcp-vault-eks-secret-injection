# Vault Agent Injector with HCP Vault & EKS

This guide shows how to configure the Vault Agent Injector to work with HCP Vault in an EKS cluster, using Kubernetes authentication and secret injection into pods.

---

## 📋 Prerequisites

- HCP Vault cluster (with namespace, e.g. `admin`)
- EKS cluster (or any Kubernetes cluster)
- `kubectl`, `helm`, and `vault` CLI tools installed

---

## Configure Vault CLI Environment

Set up your environment variables to connect to HCP Vault:

```bash
export VAULT_TOKEN=hvs.CAESILkkGxlNKBokqHC6OoRIZRxJWda0jK-secret
export VAULT_ADDR="https://vault-cluster-public-vault-8ba04362.f364634d.z1.hashicorp.cloud:8200"
export VAULT_NAMESPACE="admin"
```

---

## Install Vault Agent Injector

Install the Vault Agent Injector without a Vault server (since we're using HCP Vault):

```bash
# Add HashiCorp Helm repository
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update

# Install Vault Agent Injector configured for HCP Vault
helm install vault hashicorp/vault \
  --namespace vault --create-namespace \
  --set "server.enabled=false" \
  --set "injector.enabled=true" \
  --set "injector.externalVaultAddr=https://vault-cluster-public-vault-8ba04362.f364634d.z1.hashicorp.cloud:8200" \
  --set "injector.authPath=auth/kubernetes"
```

> **Note:** The `injector.externalVaultAddr` setting is critical for HCP Vault integration. This configures the injector to use your external HCP Vault instead of a local Vault server.

---

## Gather EKS Cluster Information

Get your EKS cluster's API endpoint and CA certificate:

```bash
# Get cluster endpoint
aws eks describe-cluster --name tfe49-cluster --region eu-west-1 \
  --query "cluster.endpoint" --output text

# Output: https://A601FB1FA57D0574317AA462C80F44C4.gr7.eu-west-1.eks.amazonaws.com

# Get CA certificate (base64 encoded)
aws eks describe-cluster --name tfe49-cluster --region eu-west-1 \
  --query "cluster.certificateAuthority.data" --output text

# Output: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0t...
```

---

## Create Kubernetes Service Accounts for Vault Authentication

### Create Vault Auth Service Account

```bash
kubectl apply -f vault-auth-service-account.yaml
```

**File: `vault-auth-service-account.yaml`**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: vault-auth
  namespace: default
```

### Create RBAC Permissions

```bash
kubectl apply -f vault-auth-rbac.yaml
```

**File: `vault-auth-rbac.yaml`**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: vault-tokenreview-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:auth-delegator
subjects:
## kind: ServiceAccount
  name: vault-auth
  namespace: default
```

### Create Service Account Token Secret

```bash
kubectl apply -f vault-auth-token.yaml
```

**File: `vault-auth-token.yaml`**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: vault-auth-token
  namespace: default
  annotations:
    kubernetes.io/service-account.name: "vault-auth"
type: kubernetes.io/service-account-token
```

### Extract the Token

```bash
kubectl get secret vault-auth-token -n default -o jsonpath="{.data.token}" | base64 --decode
```

---

## Configure Kubernetes Authentication in Vault

Set environment variables with the cluster information:

```bash
export K8S_API_URL=https://A601FB1FA57D0574317AA462C80F44C4.gr7.eu-west-1.eks.amazonaws.com
export K8S_CA_CERT=LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0t...
export TOKEN_REVIEWER_JWT=eyJhbGciOiJSUzI1NiIsImtpZCI6IkpLOHZNb29iU1BUT1hUbThG...
```

Configure the Kubernetes auth method in Vault:

```bash
vault write auth/kubernetes/config \
    kubernetes_host="$K8S_API_URL" \
    token_reviewer_jwt="$TOKEN_REVIEWER_JWT" \
    kubernetes_ca_cert="$(echo $K8S_CA_CERT | base64 --decode)" \
    issuer="https://kubernetes.default.svc.cluster.local"
```

### Verify Configuration

```bash
vault read auth/kubernetes/config
```

Expected output:
```
Key                                  Value
---                                  -----
disable_iss_validation               true
disable_local_ca_jwt                 false
issuer                               https://kubernetes.default.svc.cluster.local
kubernetes_ca_cert                   -----BEGIN CERTIFICATE-----
...
```

> ✅ This means HCP Vault now trusts your EKS cluster and can authenticate pods.

---

## Create Vault Secret and Policy

### Create a Secret in Vault

```bash
vault kv put secret/myapp db-password=testpassword
```

### Create a Policy

**File: `myapp-policy.hcl`**
```hcl
path "secret/data/myapp" {
  capabilities = ["read"]
}
```

Write the policy to Vault:

```bash
vault policy write myapp-policy myapp-policy.hcl
```

---

## Create Kubernetes Service Account for Application

```bash
kubectl apply -f myapp-sa.yaml
```

**File: `myapp-sa.yaml`**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: myapp-sa
  namespace: default
```

---

## Create Vault Role

Create a Vault role that maps the Kubernetes ServiceAccount to the Vault policy:

```bash
vault write auth/kubernetes/role/myapp-role \
    bound_service_account_names="myapp-sa" \
    bound_service_account_namespaces="default" \
    policies="myapp-policy" \
    ttl="1h"
```

### Verify the Role

```bash
vault read auth/kubernetes/role/myapp-role
```

---

## Deploy Application with Secret Injection

**File: `pod-example.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
      annotations:
        # Enable Vault Agent injection
        vault.hashicorp.com/agent-inject: "true"
        # Vault role assigned to this app
        vault.hashicorp.com/role: "myapp-role"
        # HCP Vault namespace (CRITICAL for HCP Vault!)
        vault.hashicorp.com/namespace: "admin"
        # Inject secret from Vault
        vault.hashicorp.com/agent-inject-secret-db: "secret/data/myapp"
        # Template to write the secret to a file
        vault.hashicorp.com/agent-inject-template-db: |
          {{- with secret "secret/data/myapp" -}}
          {{- $data := .Data.data -}}
          db-password="{{ index $data "db-password" }}"
          {{- end -}}
        # HCP Vault external address
        vault.hashicorp.com/agent-inject-server: "https://vault-cluster-public-vault-8ba04362.f364634d.z1.hashicorp.cloud:8200"
    spec:
      serviceAccountName: myapp-sa
      containers:
      - name: myapp
        image: alpine:3.18
        command: [ "/bin/sh", "-c" ]
        args:
          - |
            # Export secret to environment variable and write to profile
            if [ -f /vault/secrets/db ]; then
              export MY_SECRET=$(grep '^db-password=' /vault/secrets/db | cut -d'=' -f2 | tr -d '"')
              echo "export MY_SECRET='$MY_SECRET'" > /tmp/vault-env.sh
            fi
            echo "MY_SECRET is: $MY_SECRET"
            echo "To see the secret in a new shell, run: source /tmp/vault-env.sh"
            sleep 3600
```

### Deploy the Application

```bash
kubectl apply -f pod-example.yaml
```

---

## 🔍 Validate the Setup

### Check Pod Status

```bash
kubectl get pod -l app=myapp
```

Expected output:
```
NAME                     READY   STATUS    RESTARTS   AGE
myapp-79b499c898-kbpvm   2/2     Running   0          1m
```

> ✅ The pod should show `2/2` (application container + vault-agent sidecar)

### Check Application Logs

```bash
kubectl logs -l app=myapp -c myapp
```

Expected output:
```
MY_SECRET is: testpassword
```

### Check Secret File in Pod

```bash
kubectl exec -it <pod-name> -c myapp -- cat /vault/secrets/db
```

Expected output:
```
db-password="testpassword"
```

### Access Secret as Environment Variable

To access the secret as an environment variable in a new shell session:

```bash
kubectl exec -it <pod-name> -c myapp -- sh
# Inside the pod:
source /tmp/vault-env.sh
echo $MY_SECRET
# Output: testpassword
```

---

## 🔑 Key Points for HCP Vault

1. **Namespace annotation is CRITICAL**: Always include `vault.hashicorp.com/namespace: "admin"` when using HCP Vault
2. **External Vault address**: Must be configured in both Helm and pod annotations
3. **Template syntax**: Use `index` function for keys with hyphens: `{{ index $data "db-password" }}`
4. **Injector configuration**: Use `injector.externalVaultAddr` (not `injector.vaultAddr`)

---

## 🐛 Troubleshooting

### Permission Denied Error

If you see `403 permission denied` in the vault-agent-init logs:
## ✅ Verify the `vault.hashicorp.com/namespace: "admin"` annotation is present
## ✅ Check that the Vault role exists and has the correct policy

### Connection Refused Error

If you see connection refused to `vault.vault.svc:8200`:
## ✅ Ensure Helm chart is configured with `injector.externalVaultAddr`
## ✅ Restart the vault-agent-injector deployment: `kubectl rollout restart deployment vault-agent-injector -n vault`

### Template Parsing Error

If you see template parsing errors:
## ✅ Use `{{ index $data "key-with-hyphens" }}` instead of `{{ $data.key-with-hyphens }}`

---

## 📚 References

## [Vault Agent Injector Documentation](https://developer.hashicorp.com/vault/docs/deploy/kubernetes/injector/installation)
## [HCP Vault](https://cloud.hashicorp.com/products/vault)
## [Kubernetes Auth Method](https://developer.hashicorp.com/vault/docs/auth/kubernetes)

---

## ✅ Success Criteria

When everything is working correctly:
## ✅ Pod status shows `2/2 Running`
## ✅ Application logs show the secret value
## ✅ Secret file exists at `/vault/secrets/db`
## ✅ No authentication errors in vault-agent-init logs
