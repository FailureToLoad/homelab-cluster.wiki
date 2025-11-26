The first 9 commits (well, commits 2 through 9 technically) of this repository act as a step by step guide. The readme was updated along with the functionality so if you walk the history the guide will expand for each new step. I'd actually recommend doing it this way so you build up your cluster incrementally. ArgoCD uses a github repository to track and synchronize cluster state and there's some pre-work that has to be done before it can be stood up. 

**Important**
If you don't plan to use cilium I would recommend following [part 1 of artuross's blog series](https://rcwz.pl/2025-10-04-installing-talos-on-raspberry-pi-5/) and then skipping the bits in part 2 where flannel and kubeproxy are removed in favor of cilium. My code uses snapshots of cilium-prepped node definitions to generate the machine configs with the intent of setting up cilium asap. 

## Requirements

- A linux repo that supports `secret-tool`
- At least two rpi5's
- An azure subscription (or a friend with one)
- [azureCLI](https://learn.microsoft.com/en-us/cli/azure/what-is-azure-cli?view=azure-cli-latest)
- [talosctl](https://docs.siderolabs.com/talos/v1.9/reference/cli)
- [kubectl](https://kubernetes.io/docs/reference/kubectl/)
- [kubesource](https://github.com/artuross/kubesource)

## Prep/Comments

As of today (2025.11.21) the 10.7 cluster image from the talos-rpi5 repo is stable.

```bash
wget https://github.com/talos-rpi5/talos-builder/releases/download/v1.10.7-rpi5/metal-arm64.raw.zst
unzstd metal-arm64.raw.zst
```

Flash it to all the devices. Note - remember to use lsblk to check for which drive to flash to.  

For flashing an NVME make sure your pi has it set as a boot option first. After that you don't have to do anything fancy, just toss it into an external enclosure, connect it to whichever system is going to be controlling your talos cluster, and flash it as though it was a usb device. I use this [pluggable m2 enclosure](https://a.co/d/h8ynbUA).  

```bash
sudo dd if=metal-arm64.raw of=/dev/sda bs=4M status=progress conv=fsync
```

[You can use kustomize directly](https://www.reddit.com/r/kubernetes/comments/1o1owch/comment/njc8ske/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button) instead of kubesource, but I found kubesource to be pretty convenient.

Also, I'm aware that the usage of the go-keyring isn't correct since I'm setting the user attribute to a random key, but its working fine for me at the moment so I'm not quite ready to fix it. 
 
## Azure Setup - [commit 9497122](https://github.com/FailureToLoad/homelab-cluster/commit/9497122e848ceb7540eee867890dcb1e3188eaf2)

### Prerequisites

Before running any commands, ensure you have:

1. **Azure CLI installed and authenticated**:

   ```bash
   az login
   ```

2. **Required environment variables**:

   ```bash
   export AZURE_SUBSCRIPTION_ID="your-subscription-id"
   export AZURE_TENANT_ID="your-tenant-id"
   ```

   You can find your subscription ID and tenant ID with:

   ```bash
   az account show --query "{subscriptionId:id, tenantId:tenantId}" -o json
   ```

### Create Azure Infrastructure

Fill out all the environment details in `homelabtools/cmd/vaultmaker/main.go`

Run `vaultmaker` to create the Resource Group, Key Vault, and Service Principal:

```bash
make vaultmaker
```

This will check for and create any missing resources:

- Resource group
- Azure Key Vault
- Service principal
- Key Vault RBAC role assignments for the service principal
- Credentials stored in gnome keyring

If the Key Vault name is already taken globally, you'll be prompted to enter a new name.  
The service principal credentials are stored in your local keyring.  

## Cluster Configuration - [commit 94cfe2b](https://github.com/FailureToLoad/homelab-cluster/commit/94cfe2bb58f603d5c801598bb8bca8fba05e11ef)

References
- [Part 1 of artuross's blog series](https://rcwz.pl/2025-10-04-installing-talos-on-raspberry-pi-5/)

### Generate Machine Configurations

Customize the node definitions in `homelabtools/cmd/configmaker/main.go`, then run `make talosconfigs`. If for some reason you need to overwrite the stored config instead of retrieving what exists, run `make freshtalosconfigs`.

### First Time Setup

Run for each config, matching it to its IP.

```bash
cd ~/.talos
talosctl apply-config \
  --nodes "NODE_IP" \
  --endpoints "NODE_IP" \
  --file "./CONFIG_FILE_NAME.YAML" \
  --insecure
```

Then bootstrap the cluster and generate the kube config.  

```bash
talosctl bootstrap --nodes "CONTROL_PLANE_IP"
talosctl kubeconfig --nodes "CONTROL_PLANE_IP"
```

### Deploy initial config

References

- [Part 2 of artuross's blog series](https://rcwz.pl/2025-10-08-adding-cilium-to-talos-cluster/)

The cluster will be in a semi-broken state until we deploy cilium. The alternative would have been to deploy with flannel and kubeproxy, then upgrade and rip them out. Either approach is fine, I just prefer this one.  

Run `make bootstrap-secrets` to generate the initial secrets for clilum. It will also generate the initial secrets for the external-secret operator we're adding in the next step.  

Run `kubesource` from the repo root to vendor manifests, then run `./deploy.sh` to deploy changes to the cluster.

This will deploy:

1. Namespaces
1. Bootstrap generated secrets
1. Cilium CNI with kube-proxy replacement

Wait for Cilium pods to be ready:

```bash
kubectl rollout status daemonset/cilium -n core-cilium --timeout=300s
```

Verify the cluster is healthy:

```bash
kubectl get nodes
```

All nodes should remain Ready with Cilium now handling CNI and service proxying.

### Update Node Image

Before getting too far along, we should update the nodes with an image that has iscsi-tools and linux-tools.  

The iscsi-tools extension is required for services capable of mounting PVCs, like longhorn.  

The linux-tools extension just provides common linux CLI tools.

The workflow in this repo builds this image and publishes it as a package.  

Note that when I ran the upgrade, it looked to have failed part-way through with the below error, but after the node updated I saw it had the correct extensions.  

```bash
sequence error: sequence failed: error running phase 9 in upgrade sequence: task 1/1: failed, task "upgrade" failed: exit code 1
```

Upgrade the control plane first.  

```bash
talosctl upgrade --image ghcr.io/failuretoload/talos-rpi5:custom --nodes $CONTROL_PLANE
```

Once it restarts, check that it has the correct extensions.

```bash
talosctl get extensions --nodes $CONTROL_PLANE
```

Repeat the process of upgrade -> verify for all control plane nodes before moving on to workers.  

Upgrade the the worker.

```bash
talosctl upgrade --image ghcr.io/failuretoload/talos-rpi5:custom --nodes $WORKER
```

And check that the worker has the right extensions.

```bash
talosctl get extensions --nodes $WORKER
```

Again, repeat this process for all worker nodes.

## External Secrets Setup - [commit f0ad868](https://github.com/FailureToLoad/homelab-cluster/commit/f0ad86862476501e8c9fe5e83dd111529a491d26)

The External Secrets Operator syncs secrets from Azure Key Vault to Kubernetes.

### ClusterSecretStore Configuration

The `ClusterSecretStore` connects External Secrets to Azure Key Vault using Service Principal authentication.  

Run `az account show --query tenantId -o tsv` to fetch your tenantID and use it to update `k8s/core/external-secrets/app/resources/ClusterSecretStore--azure-keyvault.yaml`.

```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: azure-keyvault
spec:
  provider:
    azurekv:
      vaultUrl: "https://your-vault-name.vault.azure.net"
      authType: ServicePrincipal
      tenantId: "your-tenant-id-here"  
      authSecretRef:
        clientId:
          name: azure-secret
          namespace: core-external-secrets
          key: client-id
        clientSecret:
          name: azure-secret
          namespace: core-external-secrets
          key: client-secret
```

Note that mine has the tenant as a secret too more for paranoia's sake more than any real world requirement.  

### Deploy Cluster Secret Store

- `kubesource` from the repo root
- `./deploy.sh`

### Verify Setup

Check that the ClusterSecretStore is valid:

```bash
kubectl get clustersecretstore azure-keyvault
```

Should show `STATUS: Valid` and `READY: True`.

### External Secrets Troubleshooting

If ExternalSecrets show `SecretSyncedError`:

1. Check ClusterSecretStore status:

   ```bash
   kubectl get clustersecretstore azure-keyvault -o yaml
   ```

2. Verify service principal credentials:

   ```bash
   kubectl get secret azure-secret -n core-external-secrets -o yaml
   ```

3. Check operator logs:

   ```bash
   kubectl logs -n core-external-secrets deployment/external-secrets --tail=50
   ```

## Tailscale Operator Setup - [commit b2d8416](https://github.com/FailureToLoad/homelab-cluster/commit/b2d8416647f34cd92c893d2082529407be8a0898)

The Tailscale Kubernetes Operator enables secure access to cluster services over your tailnet.

### Tailscale Prerequisites

Before deploying the operator, you need to create OAuth credentials in your Tailscale account:

1. Configure ACL tags in your tailnet policy file

   Navigate to [Access Controls](https://login.tailscale.com/admin/acls) in the Tailscale admin console and add:

   ```json
   {
     "tagOwners": {
       "tag:k8s-operator": [],
       "tag:k8s": ["tag:k8s-operator"]
     }
   }
   ```

1. Create OAuth client:

   Go to [Trust Credentials](https://login.tailscale.com/admin/settings/trust-credentials) and create an OAuth client with:
   - **Scopes**: `Devices -> Core` (read,write), `Keys -> Auth Keys` (read,write)
   - **Tags**: `tag:k8s-operator`

1. Store OAuth credentials in Azure Key Vault:

   ```bash
   az keyvault secret set --vault-name your-vault-name --name tailscale-oauth-client --value "YOUR_CLIENT_ID"
   az keyvault secret set --vault-name your-vault-name --name tailscale-oauth-secret --value "YOUR_CLIENT_SECRET"
   ```

### Deploy Tailscale Operator

Run `kubesource` from root to vendor manifests, then `./deploy.sh`.

The operator is deployed as part of the bootstrap process:

This deploys:

1. Tailscale operator CRDs
2. Operator deployment with proper RBAC
3. ExternalSecret to sync OAuth credentials from Azure Key Vault
4. Cilium socket bypass configuration for kube-proxy replacement mode

### Verify Tailscale Deployment

Check that the operator is running:

```bash
kubectl get pods -n core-tailscale
```

The operator pod should show `Running` status.

Verify the operator joined your tailnet:

Go to [Machines](https://login.tailscale.com/admin/machines) in the Tailscale admin console and look for a node named `homelab-k8s-operator` tagged with `tag:k8s-operator`.

### Tailscale Operator Troubleshooting

If the operator fails to start:

1. **Check operator logs**:

   ```bash
   kubectl logs -n core-tailscale deployment/operator --tail=50
   ```

2. **Common errors**:
   - **"API token invalid" (401)**: OAuth credentials are incorrect. Verify secrets in Azure Key Vault match your Tailscale OAuth client
   - **"Permission denied"**: OAuth client missing required scopes (`Devices Core`, `Auth Keys`)
   - **"Tag not found"**: ACL tags not configured in tailnet policy file

3. **Verify OAuth secret**:

   ```bash
   kubectl get externalsecret -n core-tailscale
   kubectl get secret operator-oauth -n core-tailscale -o jsonpath='{.data.client_id}' | base64 -d
   ```

4. **Refresh secrets after updating Key Vault**:

   ```bash
   kubectl delete externalsecret tailscale-operator-oauth -n core-tailscale
   kubectl apply -f k8s/core/tailscale/app/resources/ExternalSecret--tailscale-oauth.yaml
   kubectl rollout restart deployment/operator -n core-tailscale
   ```

If the operator isn't appearing in your tailnet:

- Check that ACL tags are configured correctly
- Verify OAuth client has `tag:k8s-operator` assigned
- Check operator logs for authentication errors

### Cilium Compatibility

Since the cluster runs Cilium in kube-proxy replacement mode, the operator deployment includes the annotation:

```yaml
podAnnotations:
  io.cilium.no-track-port: "41641"
```

This enables socket load balancer bypass in the operator's pod namespace, required for Tailscale ingress and egress services to work correctly with Cilium.

## ArgoCD Setup - [commit f5002a8](https://github.com/FailureToLoad/homelab-cluster/commit/f5002a80d5e957b436f0a520d1036641221c4bba)

References  
- [commit f5002a8](https://github.com/FailureToLoad/homelab-cluster/commit/f5002a80d5e957b436f0a520d1036641221c4bba)

ArgoCD provides GitOps continuous deployment for the cluster. It's deployed with authentication disabled and exposed only via Tailscale for secure private access.

The important thing to note at this point is the `k8s/cluster/apps/` directory. This now holds the definitions ArgoCD uses to identify apps it should keep in sync.  

After deploying ArgoCD, cluster updates will be handled via comits to the repo. Argo will keep the cluster synced with the state of the repo's manifests. No more running `make deploy`.

### Secret Management

ArgoCD requires secrets stored in Azure Key Vault as individual flattened keys (not JSON):

- `argocd-redis-password` - Redis authentication
- `argocd-server-secretkey` - Server secret key
- `argocd-tls-crt` - TLS certificate
- `argocd-tls-key` - TLS private key
- `github-ssh-privatekey` - SSH private key for Git repos
- `github-ssh-publickey` - SSH public key for Git repos

Generate these secrets with `make argo-secrets`

**Important**: Add the generated SSH public key to your GitHub account for repository access.

### Deploy ArgoCD

Run `kubesource` first just in case.  

To reinforce the new deployment paradigm once this is live the manual deploy script has been removed from the repo.  

Deploy argo with these commands.

```bash
kubectl apply --kustomize k8s/cluster/namespaces
kubectl apply --kustomize k8s/bootstrap
kubectl apply --server-side --kustomize k8s/core/external-secrets/crds
kubectl apply --kustomize k8s/core/external-secrets/app
kubectl apply --server-side --kustomize k8s/core/argocd/crds
kubectl apply --kustomize k8s/core/argocd/app
```

This applies:

1. ArgoCD CRDs
2. ArgoCD application manifests
3. ExternalSecrets for ArgoCD credentials (redis password, server secret, GitHub SSH key)

### Verify Deployment

Check that all pods are running:

```bash
kubectl get pods -n core-argocd
```

All pods should show `Running` status. If `argocd-server` is in `CrashLoopBackOff`, it likely started before secrets were synced. Restart it:

```bash
kubectl rollout restart deployment/argocd-server -n core-argocd
```

### Access ArgoCD UI

The `k8s/core/argocd/app/resources/Ingress--argocd.yaml` file defines how ArgoCD's UI is exposed over your tailnet.  

The most important bit in there is the host name in the tls section. You'll see a new machine with this name in your tailscale admin dash. It's also the subroute you'll access it through, e.g. `argocd.yourtailnet.ts`  

### ArgoCD Troubleshooting

If ExternalSecrets fail to sync:

1. Verify ClusterSecretStore is ready (see External Secrets Setup section)
2. Check that secrets exist in Azure Key Vault:

   ```bash
   az keyvault secret list --vault-name your-vault-name --query "[?contains(name, 'argocd') || contains(name, 'github')]"
   ```

3. Check ExternalSecret status:

   ```bash
   kubectl get externalsecrets -n core-argocd
   ```

If pods are failing:

1. Check argocd-server logs:

   ```bash
   kubectl logs -n core-argocd deployment/argocd-server
   ```

2. Verify secrets were created:

   ```bash
   kubectl get secrets -n core-argocd
   ```
## Metrics Server - [commit 4b3acd5](https://github.com/FailureToLoad/homelab-cluster/commit/4b3acd5e225f10134e7194d7cd622f3eab4d36c1)

**This step is optional.**

The metrics server isn't for reporting like prometheus, it just enables use of quick spot-check tools like `kubectl top` to see what pods/nodes are hogging resources.

## Longhorn - [commit 74ab72c](https://github.com/FailureToLoad/homelab-cluster/commit/74ab72cef0058e7d2a3acc51aac9e18fdeba4179)
**This step is optional.**

Longhorn is distributed block storage. Its incredibly flexible but I'm mostly using it to expose PVCs and to sync data across nodes so I don't end up locking specific pods to specific nodes. 

Follow the same general set up you did for the metrics server.  

## Observability Stack - [commit d1da7d0](https://github.com/FailureToLoad/homelab-cluster/commit/d1da7d091f3dd322d57dadd49db91dea7abfb5d9)

**This step is very optional.**

I enjoy having this stack in place to centralize my logs and easily graph out different scenarios for data-driven changes. 

By default grafana will be accessible at `grafana.yourtailnet.ts`. You can change this in the ingress rules for grafana.

### Grafana Secrets

Grafana requires admin credentials stored in Azure Key Vault:

- `grafana-admin-user` - Admin username
- `grafana-admin-password` - Admin password

Store these in your Key Vault:

```bash
az keyvault secret set --vault-name your-vault-name --name grafana-admin-user --value "admin"
az keyvault secret set --vault-name your-vault-name --name grafana-admin-password --value "YOUR_SECURE_PASSWORD"
```
