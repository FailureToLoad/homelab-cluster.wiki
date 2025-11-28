Commits 2-8 of this repo can be followed as a step by step guide for standing up your cluster if you walk the history commit by commit. The readme will also be contextualized for the commit you're working from with the exception of commit 8. No reason there, just a very smooth brained moment in not updating the readme when I committed that one combined with being too lazy to rebase and fix it.

## Requirements

- A linux repo that supports `secret-tool`

This is purely because I don't like storing sensitive information in env variables. If this is overkill or you're on an OS that can't support keyring storage, just update the [local](https://github.com/FailureToLoad/homelab-cluster/blob/main/homelabtools/local/keyring.go) package in homelabtools such that the get and set funcs operate against whatever your preferred value reference pattern is.

- At least two rpi5's

I run a cluster with one 16gb and three 8gb rpi5's. [According to talos documentaion](https://docs.siderolabs.com/talos/v1.10/getting-started/system-requirements#recommended), my setup is very much overkill.
 
- go v1.25 or higher
- [make](https://man7.org/linux/man-pages/man1/make.1.html)
- [talosctl](https://docs.siderolabs.com/talos/v1.11/getting-started/talosctl)
- [kubectl](https://kubernetes.io/docs/reference/kubectl/)
- An azure subscription (or a friend with one)
- [azureCLI](https://learn.microsoft.com/en-us/cli/azure/)

The azure requirements are very optional and just depend on how you're going to store secrets. The external secrets operator can be configured for [many different types of secret stores](https://external-secrets.io/latest/provider/aws-secrets-manager/). If you opt not to use azure then you can skip setting up the key vault and you'll need to make sure you configure external-secrets with your chosen secret manager.  

Note that I'm not choosing azure keyvault for some kind of secret advantage or preference, I just get dev credits for azure and figured why not make use of them.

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

Also, I'm aware that the usage of the go-keyring isn't correct since I'm setting the user attribute to a random key, but its working fine for me at the moment so I'm quite ready to fix it.  

## Azure Setup - [commit 6bc6ad2](https://github.com/FailureToLoad/homelab-cluster/commit/6bc6ad2563ac5ec5aec8efa49f9569cc19450be1)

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

## Cluster Configuration - [commit d6616e9](https://github.com/FailureToLoad/homelab-cluster/commit/d6616e955b347f3d5e7b71c808c706eb8adda37e)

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

## Deploy initial config

References

- [Part 2 of artuross's blog series](https://rcwz.pl/2025-10-08-adding-cilium-to-talos-cluster/)

The cluster will be in a semi-broken state until we deploy cilium. The alternative would have been to deploy with flannel and kubeproxy, then upgrade and rip them out. Either approach is fine, I just prefer this one.  

Run `make ciliumsecrets` to generate the initial secrets for clilum.  
Run `make cilium` to perform the following actions:

1. Deploy namespaces with secrets
1. Deploy Cilium CNI with kube-proxy replacement
1. Wait for the rollout to complete with a 2 minute timout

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

Note that when I ran the upgrade, it looked to have failed part-way through with the below error, but after the machine restarted I saw it had the correct extensions.  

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

## External Secrets Setup - [commit c79e408](https://github.com/FailureToLoad/homelab-cluster/commit/c79e4082bca00fda6fa0a2e0a6147a7e8dcf98d9)

The External Secrets Operator syncs secrets from Azure Key Vault to Kubernetes.

### ClusterSecretStore Configuration

The `ClusterSecretStore` connects External Secrets to Azure Key Vault using Service Principal authentication.  

Run `az account show --query tenantId -o tsv` to fetch your tenantID and use it to update `cluster/apps/external-secrets/azure-keyvault.yaml`.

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

Run `make azuresecrets` from the repo root to generate/fetch the service principal creds the operator needs to connect to the keyvault.  
Run `make external-secrets` to deploy the external secrets operator to the cluster.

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

## Cert Manager Setup - [commit c9b1476](https://github.com/FailureToLoad/homelab-cluster/commit/c9b14769099ad5d247174a332210bfefd2968499)

Applying cert manager is a lot more hands off than the rest because we only need it for self-signed cluster certs.  

Just run `make cert-manager`.  

If you run into this error:

```bash
Error from server (InternalError): Internal error occurred: failed calling webhook "webhook.cert-manager.io": failed to call webhook: Post "https://cert-manager-webhook.core-cert-manager.svc:443/validate?timeout=30s": dial tcp xx.xx.xx.xx:443: connect: operation not permitted
```

It means the issuers were applied too soon after the cert manager was launched, relaunching the issuers should remedy the problem.  

```bash
kubectl apply -k cluster/apps/cert-manager/issuers --server-side
```

## Connect Cilium to Cert Manager - [commit 58e035e](https://github.com/FailureToLoad/homelab-cluster/commit/58e035ebef8d14751df6a0d7cacb78b6e5223ffe)

Now that cert manager is live this commit changes how cilium sources it secrets. Just run `make cilium` to deploy the changes.

After it deploys you can verify by running `kubectl get certificates -n core-cilium`.

The output should look like this.  

```bash
NAME                        READY   SECRET                      
hubble-relay-client-certs   True    hubble-relay-client-certs   
hubble-server-certs         True    hubble-server-certs         
```

The old secrets will still exist in the cluster. Run `kubectl delete secret cilium-ca -n core-cilium` to drop them.  

Verify by running `kubectl get secrets -n core-cilium`. You should just see the `hubble-relay-client-certs` and `hubble-server-certs` secrets.

## Tailscale Operator Setup - [commit cf4e67b](https://github.com/FailureToLoad/homelab-cluster/commit/cf4e67b10ded4024f3dfeb3b94830c787d005461)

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

Run `make tailscale`.  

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

1. Check operator logs:

   ```bash
   kubectl logs -n core-tailscale deployment/operator --tail=50
   ```

2. Common errors:
   - **"API token invalid" (401)**: OAuth credentials are incorrect. Verify secrets in Azure Key Vault match your Tailscale OAuth client
   - **"Permission denied"**: OAuth client missing required scopes (`Devices Core`, `Auth Keys`)
   - **"Tag not found"**: ACL tags not configured in tailnet policy file

3. Verify OAuth secret:

   ```bash
   kubectl get externalsecret -n core-tailscale
   kubectl get secret operator-oauth -n core-tailscale -o jsonpath='{.data.client_id}' | base64 -d
   ```

4. Refresh secrets after updating Key Vault:

   ```bash
   kubectl delete externalsecret tailscale-operator-oauth -n core-tailscale
   kubectl apply -f core/apps/tailscale/operator-oauth.yaml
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

## ArgoCD Setup - [commit e340898](https://github.com/FailureToLoad/homelab-cluster/commit/e34089847b8744bb43306c4d8f21d73aa495fd4e)

ArgoCD provides GitOps continuous deployment for the cluster. It's deployed with authentication disabled and exposed only via Tailscale for secure private access.

After configuring ArgoCD in the next step, cluster updates will be handled via comits to the repo. Argo will keep the cluster synced with the state of the repo's manifests. No more make commands.

### Secret Management

ArgoCD requires github ssh creds to be stored in Azure Key Vault as individual flattened keys (not JSON):

- `github-ssh-privatekey` - SSH private key for Git repos

- `github-ssh-publickey` - SSH public key for Git repos

Generate these secrets with `./scripts/make-github-ssh.sh`, then add the generated SSH public key to your GitHub account for repository access.

### Deploy ArgoCD

Run `make argocd` to stand up a blank instance of argo.  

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

The `cluster/apps/argocd/ingress.yaml` file defines how ArgoCD's UI is exposed over your tailnet.  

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
## ArgoCD Configuration - [commit 0dc4dc4](https://github.com/FailureToLoad/homelab-cluster/commit/0dc4dc474c53dd757508c1c8af8524df78a7bb6d)

In order for ArgoCD to manage the cluster it needs to know where to source manifests from and what values to apply. At a basic level it does this via [applications](https://argo-cd.readthedocs.io/en/stable/user-guide/multiple_sources/). An application is basically ArgoCD's abstraction for a manifest and its supporting resources. I prefer to work directly with application files due to the sense of control it gives me, but [application sets](https://argo-cd.readthedocs.io/en/stable/user-guide/application-set/) can be used to generate applications.  

In this commit, the repo takes on a pretty drastic change. Most of the make file commands get dropped and even some of the go code is deleted to reflect that we now trust ArgoCD to manage our cluster.

In a [later commit](https://github.com/FailureToLoad/homelab-cluster/commit/e90edfd72d9ceee57a991fa5d2178ce0090862da) I caught a problem with my deployment ordering and applied sync waves. Sync waves let you declare the order your applications follow when syncing happens. I applied the following waves.

- 0: namespaces
- 1: cilium, external-secrets, 
- 2: cert-manager, argocd, tailscale, metrics-server, longhorn
- 3: grafana, loki, prometheus, alloy
- 4: my own applications

Secrets are associated with namespaces so I usually define them together which means I need namespaces to always be the first to deploy changes. Everything else is just what made sense at the time, you could easily simplify this down to just being namespaces in wave 0 and everything else in wave 1. 

## Basic Process for Adding New Apps

1. Define your application file in `cluster/apps`and add it to `cluster/apps/kustomization.yaml`
1. If you need a new namespace, define it in `cluster/namespaces` and add it to `cluster/namespaces/kustomization.yaml`
1. If your app needs extra resources, define them in `cluster/resources/appname/`, then reference them from your application file

### Resources I Added

- metrics-server for enabling commands such as `kubectl top` which gives convenient at-a-glance resource usage 
- longhorn for enabling the usage of PVCs
- grafana/loki/prometheus with alloy data collectors for centralized logging and metrics

I didn't feel like getting into using cloud storage for my observability stack so I added longhorn to define PVCs. 
