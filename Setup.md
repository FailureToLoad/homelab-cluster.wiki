Commits 2-10 of this repo can be followed as a step by step guide for standing up your cluster if you walk the history commit by commit.  

I use [Bitwarden Secrets Manager](https://bitwarden.com/products/secrets-manager/) for secret storage. It's free for small projects and integrates well with external-secrets.  

My cluster consists of four raspberry pi 5's (8gb x3, 16gb x1). This is overkill honestly but I have them so why not. I run them in an HA configuration with three tainted control plane nodes and one dedicated worker.  

## Requirements

- At least two rpi5's
- [talosctl](https://docs.siderolabs.com/talos/v1.9/reference/cli)
- [kubectl](https://kubernetes.io/docs/reference/kubectl/)
- [flux](https://fluxcd.io/flux/installation/)

## Prep/Comments

I got pretty tired of having to patch my nodes after deploying them, so I set up an actions workflow to just created the ready-to-use base image. Check my [releases page](https://github.com/FailureToLoad/homelab-cluster/releases/) for base images that already have the [linux-tools](github.com/siderolabs/extensions/pkgs/container/util-linux-tools) and [iscsi-tools](https://github.com/siderolabs/extensions/pkgs/container/util-linux-tools) extensions installed.  

I also updated my bootstrapper program to embed the cilium manifest. This means when you apply configs you'll automatically start with cilium instead of having to do a fast-follow to patch it in.  

```bash
wget https://github.com/FailureToLoad/homelab-cluster/releases/download/v1.11.5-1/metal-arm64.raw.zst
unzstd metal-arm64.raw.zst
```

Flash it to all the devices. Note - remember to use lsblk to check for which drive to flash to.  

For flashing an NVME make sure your pi has it set as a boot option first. After that you don't have to do anything fancy, just toss it into an external enclosure, connect it to whichever system is going to be controlling your talos cluster, and flash it as though it was a usb device. I use this [pluggable m2 enclosure](https://a.co/d/h8ynbUA).  

```bash
sudo dd if=metal-arm64.raw of=/dev/sdx bs=4M status=progress conv=fsync
```

## Cluster Configuration - [commit 5a7c33b](https://github.com/FailureToLoad/homelab-cluster/commit/5a7c33befc4f8fc1dcdd97a68c142a343defc857)

References

- [Part 1 of artuross's blog series](https://rcwz.pl/2025-10-04-installing-talos-on-raspberry-pi-5/)

### Generate Machine Configurations

Customize the node definitions in `bootstrapper/main.go`, then run `make bootstrap`. The values with be stored at `~/.talos/cluster.json` and re-used until deleted. This allows for regenerating configs to modify values without overwriting certs. If you don't change `bootstrapper/main.go` you will end up with my 3x control plane 1x worker config.

### First Time Setup

Run for each config, matching it to its IP.

```bash
cd ~/.talos
talosctl apply-config --nodes "NODE_IP" --endpoints "NODE_IP" --file "./CONFIG_FILE_NAME.YAML" --insecure
```

After all control-plane configs are applied, bootstrap the cluster once against a single control-plane node (do not repeat on other CPs). Then generate a kubeconfig that targets all control-plane endpoints (or your VIP) so kubectl keeps working if one node is down. I'm using made up IPs as an example here:  

```bash
talosctl bootstrap --nodes "192.168.5.1" --endpoints "192.168.5.1"
talosctl kubeconfig --nodes "192.168.5.1" --endpoints "192.168.5.1,192.168.5.3"
```

Once bootstrapped, set Talos to talk to all control planes (or your control-plane VIP) for day-to-day commands:

```bash
talosctl config endpoints "192.168.5.1" "192.168.5.3"
```

For convenience, I keep a `Makefile` in my .talos directory. That's mostly because I have a tendency to tinker and subsequently ruin my cluster when the urge strikes me.

```Makefile
.PHONY: batman nightwing redhood robin setup batman-update nightwing-update redhood-update robin-update update bootstrap

batman:
 @echo "Applying config to batman (control plane) at $$NODE1..."
 talosctl apply-config --nodes "$$NODE1" --endpoints "$$NODE1" --file "./dm-homelab-batman-controlplane.yaml" --insecure

nightwing:
 @echo "Applying config to nightwing (control plane) at $$NODE2..."
 talosctl apply-config --nodes "$$NODE2" --endpoints "$$NODE2" --file "./dm-homelab-nightwing-controlplane.yaml" --insecure
 
redhood:
 @echo "Applying config to redhood (control plane) at $$NODE3..."
 talosctl apply-config --nodes "$$NODE3" --endpoints "$$NODE3" --file "./dm-homelab-redhood-controlplane.yaml" --insecure

robin:
 @echo "Applying config to robin (worker) at $$NODE4..."
 talosctl apply-config --nodes "$$NODE4" --endpoints "$$NODE4" --file "./dm-homelab-robin-worker.yaml" --insecure

bootstrap:
 @echo "30 second grace period"
 sleep 30
 @echo "Bootstrapping etcd on batman..."
 talosctl bootstrap --nodes "$$NODE1" --endpoints "$$NODE1"
 @echo "10 second grace period"
 sleep 10
 @echo "Configuring kubeconfig and endpoints..."
 talosctl kubeconfig --nodes "$$NODE1" --endpoints "$$NODE1,$$NODE2,$$NODE3"
 talosctl config endpoints "$$NODE1" "$$NODE2" "$$NODE3"
 @echo "Cluster bootstrapped"
 @echo "Check cluster health with: talosctl health"

setup: batman nightwing redhood robin bootstrap

batman-update:
 @echo "Applying config to batman (control plane) at $$NODE1..."
 talosctl apply-config --nodes "$$NODE1" --endpoints "$$NODE1" --file "./dm-homelab-batman-controlplane.yaml" 

nightwing-update:
 @echo "Applying config to nightwing (control plane) at $$NODE2..."
 talosctl apply-config --nodes "$$NODE2" --endpoints "$$NODE2" --file "./dm-homelab-nightwing-controlplane.yaml" 
 
redhood-update:
 @echo "Applying config to redhood (control plane) at $$NODE3..."
 talosctl apply-config --nodes "$$NODE3" --endpoints "$$NODE3" --file "./dm-homelab-redhood-controlplane.yaml" 

robin-update:
 @echo "Applying config to robin (worker) at $$NODE4..."
 talosctl apply-config --nodes "$$NODE4" --endpoints "$$NODE4" --file "./dm-homelab-robin-worker.yaml" 

update: batman-update nightwing-update redhood-update robin-update
 @echo "Update commands issued"
```

## Cert Manager - [commit ca54b32](https://github.com/FailureToLoad/homelab-cluster/commit/ca54b32831f8139ac159ccf17f3757c4d4981cf2)

At this point in the setup process the certs that cilium uses aren't really accessible due to being deployed by the inline manifest. We want cert-manager to handle them since it can perform automated renewal of TLS certs before they expire. I'm also just not a fan of managing raw certs.

Refer to the linked commit for the real setup steps. It has a make command for doing the following actions:

1. Deploy cert manager
1. Annotate the previously inline cilium secrets
1. Annotate the previously inline hubble secrets
1. Deploy a cluster issuer resource for cilium's certs which uses the annotations to give cert-manager ownership going forward 

## External Secrets - [commit 249271e](https://github.com/FailureToLoad/homelab-cluster/commit/249271e0106d3b4815176278dd9c6d6075bf1ac7)

I previously was using azure keyvault but it caused me to spend a bit too much time in Entra ID than I wanted for a hobby. I moved over to Bitwarden Secret Manager instead. Its exactly the tool I want for a hobby project - stores secrets, allows controls access rights to those secrets based on machine or user.

### Vault Setup

Before running any commands, ensure you have the bitwarden secrets manager CLI installed.

[Relevant docs are here](https://bitwarden.com/help/secrets-manager-cli/)

Since I'm on linux I'll give the short and sweet details.

- Go to the [releases page](https://github.com/bitwarden/sdk-sm/releases) of their github repo and download the latest `unknown-linux-gnu` zip that matches your architecture. For me that was `bws-x86_64-unknown-linux-gnu-1.0.0.zip`.
- It just contains the executable, extract or move it to `~/.local/bin` and ensure `~/.local/bin` is in the path variable of your bashrc/zprofile/whateverfile

For now you should make the following on the secret manager website.

1. A project.
1. A machine account.
1. A test secret. I called mine testsecret with a value of 'secret value'.

Make the project first, then jot down its UUID.  
Make the machine account next and jot down its access token. Make sure to
associate the machine account with the project.  
After the machine account exists, click on it and go to the config tab. Jot down the org id.

Set them in your `.bashrc`

```bash
export BWS_ACCESS_TOKEN=""
export BWS_PROJECT_ID=""
export BWS_ORG_ID=""
```

Source your bashrc or open a new terminal, then run the make command from the commit to deploy it. This one caused me a lot of back and forth when I was redoing my cluster so don't be surprised if I goofed in codifying a manual step.  

### Verify External Secrets

Run the following in terminal to connect an external secret to your test secret

```bash
cat <<EOF | kubectl apply -f -
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: testsecret
  namespace: default
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: bitwarden-secrets
    kind: ClusterSecretStore
  target:
    name: testsecret
  data:
  - secretKey: value
    remoteRef:
      key: testsecret
EOF
```
Use these commands after it deploys to carry out verification.

| Command | Reason | Desired Result |
|---------|--------|----------------|
| `kubectl get externalsecret testsecret -n default` | Verify sync status | SecretSynced condition shows True |
| `kubectl get secret testsecret -n default -o jsonpath='{.data.value}' \| base64 -d` | View secret value | Outputs the value of the secret you set |
| `kubectl delete externalsecret testsecret -n default` | Cleanup test value | ExternalSecret removed |

## Tailscale Operator Setup - [commit 1629fe8](https://github.com/FailureToLoad/homelab-cluster/commit/1629fe8a9ffe51735fc7bba133093ce7cd573099)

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

1. Store OAuth credentials in Bitwarden Secrets Manager:

Store the client id as `tailscale-oauth-client`  
Store the client secret as `tailscale-oauth-secret`  

### Deploy Tailscale Operator

Tailscale is deployed automatically by Flux after external-secrets is ready.

To check status:

```bash
flux get helmrelease tailscale-operator -n tailscale
kubectl get pods -n tailscale
```

### Verify Tailscale Deployment

Check that the operator is running:

```bash
kubectl get pods -n tailscale
```

The operator pod should show `Running` status.

Verify the operator joined your tailnet:

Go to [Machines](https://login.tailscale.com/admin/machines) in the Tailscale admin console and look for a node named `homelab-k8s-operator` tagged with `tag:k8s-operator`.

### Tailscale Operator Troubleshooting

If the operator fails to start:

1. Check operator logs:

   ```bash
   kubectl logs -n tailscale deployment/operator --tail=50
   ```

2. Errors I personally ran into:
   - **"API token invalid" (401)**: OAuth credentials are incorrect. Verify secrets in secrets manager match your Tailscale OAuth client
   - **"Permission denied"**: OAuth client missing required scopes (`Devices Core`, `Auth Keys`)
   - **"Tag not found"**: ACL tags not configured in tailnet policy file

3. Verify OAuth secret:

   ```bash
   kubectl get externalsecret -n tailscale
   kubectl get secret operator-oauth -n tailscale -o jsonpath='{.data.client_id}' | base64 -d
   ```

4. Refresh secrets after updating Bitwarden:

   ```bash
   kubectl annotate externalsecret -n tailscale operator-oauth force-sync=$(date +%s) --overwrite
   kubectl rollout restart deployment/operator -n tailscale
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

## Flux GitOps Bootstrap - [commit a505471](https://github.com/FailureToLoad/homelab-cluster/commit/a50547154e95a4c5ab0ee27d7433b48ad87451c0)

This cluster uses [Flux](https://fluxcd.io/) for GitOps-based management. All applications are defined as HelmReleases and managed declaratively. The linked commit is also the point in the history where I clean out the Makefile of manual deploy commands to reinforce that we want flux to handle all deploy processes.

### Bootstrap Flux

Run `make flux-bootstrap` from the repo root. This will:

1. Create required secrets from environment variables
2. Install Flux components to the cluster
3. Create a deploy key for the Git repository
4. Configure Flux to sync from the `cluster/` directory

You'll need a GitHub personal access token (classic) with `repo` scope. Create one at [GitHub Settings > Developer settings > Personal access tokens](https://github.com/settings/tokens).

Alternatively, run manually:

```bash
export GITHUB_TOKEN=<your-github-token>
make pre-secrets
flux bootstrap github \
  --owner=FailureToLoad \
  --repository=homelab-cluster \
  --branch=main \
  --path=./cluster \
  --personal
```

### Verify Flux Status

```bash
flux get all
flux get kustomizations
flux get helmreleases -A
```

### Migrate Existing Apps

I probably should have gotten Flux set up asap rather than wait this long. Flux gets deployed with an extremely small set of apps to prevent overwhelming it. I had to progressively migrate each app after I confirmed it was healthy.

- [Cert Manager](https://github.com/FailureToLoad/homelab-cluster/commit/b3c85b0cf9b43179b7a932a85345f4f729c12a85)
- [Cilium](https://github.com/FailureToLoad/homelab-cluster/commit/c10a5857b7e649ef4761e8b652301bcba26fe0bb) and save yourself a headache by applying [this fix](https://github.com/FailureToLoad/homelab-cluster/commit/834dba043760af69046c7725ccc20a1e2949d8eb) BEFORE you break the cert-manager/cilium association like I did. This is probably the right point to also [add the health checks I noticed were missing](https://github.com/FailureToLoad/homelab-cluster/commit/3cafba54d13672c61445ed154a67dd1090868874).
- [External Secrets](https://github.com/FailureToLoad/homelab-cluster/commit/14f64a5083d3cfa7ff2f9e3c45097531ca7b48ce)
- [Tailscale](https://github.com/FailureToLoad/homelab-cluster/commit/0e9460504c670dcf7015bc39a68af3c4b0529853)

Flux manages applications via dependencies defined in `cluster/flux-system/apps.yaml`. After migration the order should be:

1. **namespaces** - Creates all required namespaces with ExternalSecrets
2. **cert-manager** - TLS certificate management
3. **cilium** - CNI and certificate resources
4. **external-secrets** - Secrets synchronization from Bitwarden
5. **tailscale** - Tailscale operator for secure access

## Basic Process for Adding New Apps

### Directory Structure

These are the basic files needed for an app.

```text
cluster/
├── namespaces/
│   ├── kustomization.yaml                 # Bundles all the namespaces
│   └── yourappname.yaml                         # Name of your namespace + optional ExternalSecrets
├── apps/yourappname/
│   ├── kustomization.yaml                 # Bundles all resources
│   └── helmrelease.yaml / deployment.yaml # Describes how to deploy the resource
└── flux-system/
    ├── apps.yaml                          # References the app's kustomization so flux knows to deploy it
    └── helm-repositories.yaml             # Tracks helm repos used in the cluster
```

### Steps

1. Create namespace file at `cluster/namespaces/yourappname.yaml` with the Namespace resource and any ExternalSecrets needed

   - Note: its not required to bundle the secrets this way, I just prefer to keep the secrets with the namespace since my step 1 is always syncing namespaces

1. Add namespace to kustomization in `cluster/namespaces/kustomization.yaml`
1. Create app directory at `cluster/apps/myapp/` with a `kustomization.yaml` listing your resources
1. Add Flux Kustomization to `cluster/flux-system/apps.yaml` with appropriate `dependsOn` entries

If you're using a helm chart, add a `helmrelease.yaml` to `apps/yourappname` that describes all the values and pins the chart version. Then make sure to add an entry in `cluster/flux-system/helm-repositories.yaml` for the helm chart you're using.

If you're using anything other than a helm chart just make sure all the resources that define your app are referenced in your app's `kustomization.yaml`.  

Once you're ready to deploy, just push and flux will eventually pick up the changes. You can also force a reconcile with `flux reconcile kustomization flux-system --with-source`.
