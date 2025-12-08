**In no way shape or form am I saying my method of achieving this is safe, secure, or wise. This is just one possible approach.**

Following this document will set you up to expose applications to the public internet. I highly suggest you already have a plan for protecting your hosted applications once you've verified they're live.

I have a few side projects I want to expose to the internet, just tools for making my life easier or fun things to share with friends. This is the flow I decided on.

```mermaid
flowchart LR

request --> cloudflare
cloudflare --> |tunnel|cloudflared

subgraph Cluster
    cloudflared --> traefik
    traefik -->|ingress route 1| S1(service 1)
    traefik --> |ingress route 2|S2(service 2)
    traefik --> |ingress route N|SN(service N)
end
```

I could also accomplish this with a cloudflare tunnel per exposed service but I decided against it for a few reasons.

1. I want to keep as much of the cluster's config in the repo as possible and there's some manual setup to the tunnels
1. A reverse proxy is pretty useful to have, especially when it's attached to the sole external access point of the cluster
1. It sets up a pretty clean pattern of Traefik handling routing for exposed services while Tailscale handles it for internal services

---

## Cloudflare Tunnel (cloudflared)

The tunnel provides a secure outbound-only connection from the cluster to Cloudflare's edge.

### Tunnel Components

| Component | Location |
|-----------|----------|
| Deployment | `cluster/apps/cloudflared/deployment.yaml` |
| Namespace + Secrets | `cluster/namespaces/edge.yaml` |
| Flux Kustomization | `cluster/flux-system/apps.yaml` (cloudflared) |

---

## Traefik (Reverse Proxy)

Traefik handles all routing for externally-exposed services using IngressRoute CRDs.

### Traefik Components

| Component | Location |
|-----------|----------|
| HelmRelease | `cluster/apps/traefik/helmrelease.yaml` |
| Dashboard Ingress | `cluster/apps/traefik/ingress.yaml` |
| Application Routes | `cluster/apps/traefik/routes.yaml` |
| Flux Kustomization | `cluster/flux-system/apps.yaml` (traefik) |

### Key Configuration Choices

```yaml
providers:
  kubernetesCRD:
    enabled: true
    allowCrossNamespace: true
  kubernetesIngress:
    enabled: false

service:
  type: ClusterIP

tlsStore:
  default:
    defaultCertificate:
      secretName: data-monster-wildcard-tls
```

- `kubernetesIngress: false`: Creates clean separation between Tailscale (uses `Ingress`) and Traefik (uses `IngressRoute`)
- `ClusterIP`: cloudflared runs inside the cluster and uses internal DNS to reach Traefik directly
- `defaultCertificate`: Fallback TLS cert if none specified in IngressRoute

---

## Origin CA (End-to-End TLS)

TLS usually terminates at the tunnel, but I'm paranoid and wanted true end-to-end encryption. Origin CA issues certificates that Cloudflare trusts, enabling strict TLS from edge to origin.

### Origin CA Components

| Component | Location |
|-----------|----------|
| CRDs (GitRepository) | `cluster/apps/origin-ca-issuer-crds/crds.yaml` |
| HelmRelease | `cluster/apps/origin-ca-issuer/helmrelease.yaml` |
| OriginIssuer + Certs | `cluster/apps/cloudflare-certs/certificates.yaml` |
| API Token Secret | `cluster/namespaces/edge.yaml` |
| Flux Kustomizations | `cluster/flux-system/apps.yaml` (origin-ca-issuer-crds, origin-ca-issuer, cloudflare-certs) |

---

## Adding a New Service (Step by Step)

### Prep

#### Create a tunnel

- Go to the [cloudflare zero trust dashboard](https://one.dash.cloudflare.com/)
- In the left hand nav expand the Networking section and click on Connectors
- In the Cloudflare Tunnels tab click on the new connector button
- Select your tunnel type -> Cloudflared
- Name your tunnel -> Whatever you want -> Save (bottom right)
- Install and Run Connectors -> Select Docker, then copy just the token value (starts with `eyJ...`)
- Save the token in your vault as `cloudflared-tunnel-token`
- Either leave the route configuration blank or put in placeholders in order to finish setup, we'll fill it out completely in a later step

#### Create an API Token

The Origin CA Issuer needs an API token to request certificates from Cloudflare.

- Go to <https://dash.cloudflare.com/profile/api-tokens>
- Select Create Token
- Select Create Custom Token
- Permissions ([docs](https://github.com/cloudflare/origin-ca-issuer?tab=readme-ov-file#api-token)):
  - Zone
  - SSL and Certificates
  - Edit
- Scope to your domains
- Create Token
- Save the token in your vault as `cloudflare-origin-ca-token`

#### Deploy Resources

Make sure all the resources detailed in this doc have been deployed. Flux handles deploy order via dependencies:

1. `namespaces` (creates edge namespace + secrets)
2. `origin-ca-issuer-crds` (CRDs from upstream GitHub)
3. `origin-ca-issuer` (controller)
4. `cloudflare-certs` (OriginIssuer + Certificate)
5. `traefik` (reverse proxy)
6. `cloudflared` (tunnel)

### Step 1: Certificate

Add your cert details to `cluster/apps/cloudflare-certs/certificates.yaml`:

```yaml
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: example-wildcard
  namespace: edge
spec:
  secretName: example-wildcard-tls
  dnsNames:
    - "example.com"
    - "*.example.com"
  duration: 2160h
  renewBefore: 168h
  issuerRef:
    group: cert-manager.k8s.cloudflare.com
    kind: OriginIssuer
    name: cloudflare-origin-issuer
```

### Step 2: IngressRoute

Add your IngressRoute to `cluster/apps/traefik/routes.yaml`.

The IngressRoute must be in the `edge` namespace (where Traefik lives). Traefik only watches for IngressRoutes in its own namespace. The `allowCrossNamespace` setting lets routes *target* services in other namespaces, but the route itself must be discoverable by Traefik.

```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: my-service
  namespace: edge
spec:
  entryPoints:
    - websecure
  routes:
    - match: Host(`myservice.example.com`)
      kind: Rule
      services:
        - name: my-service
          namespace: my-namespace
          port: 8080
  tls:
    secretName: example-wildcard-tls
```

### Step 3: Cloudflare Public Hostname

First, get your traefik service DNS endpoint.

```bash
kubectl get svc traefik -n edge -o jsonpath='{.metadata.name}.{.metadata.namespace}.svc.cluster.local:{.spec.ports[?(@.name=="websecure")].port}'
```

In the [Cloudflare One dashboard](https://one.dash.cloudflare.com):

1. Go to Networks -> Connectors -> Cloudflare Tunnels -> Select your tunnel -> Edit
1. Click Published Application Routes -> Add a published application route
1. Host Name

   - Required
     - Domain: the base route e.g. `example.com`
   - Optional
     - Subdomain: the DNS record does not have to exist in advance, cloudflare will handle it for you
     - Path: also optional. None of my connectors use these so I can't give guidance on them

1. Service

   - Type: HTTPS
   - URL: Your traefik service endpoint. This is mine: `traefik.edge.svc.cluster.local`

1. Expand Additional Application Settings
1. Expand TLS Settings
1. Set Origin Server Name to one of the domains from your CA api key. `example.com`

### Step 4: Commit and Deploy

Push to the repo. Flux will sync the changes.

```bash
git add . && git commit -m "Add new service route" && git push
flux reconcile kustomization flux-system --with-source
```

---

## Rudimentary Security

We can set up Cloudflare to have some basic front-door security. By adding a few access policies and associating them to an access application that watches your site, you can have Cloudflare protect your site with one time access codes sent directly to email.

### Add a `deny-all` Policy

- Open the [Cloudflare One dashboard](https://one.dash.cloudflare.com)
- Go to Access Controls -> Policies -> Add a policy
- Policy Name: deny-all
- Action: Block
- Session Duration: 24 hours
- Add Rules
  - Selector: Everyone
- Save (bottom right)

### Add a `allow-emails` Policy

- Go to Access Controls -> Policies -> Add a policy
- Policy Name: allow-emails
- Action: Allow
- Session Duration: 24 hours
- Include Rule
  - Selector: Emails
  - Value: your email
- Save (bottom right)

### Add an Application

- Go to Access Controls -> Applications -> Self Hosted
- Application Name: Whatever you want
- Session Duration: 24 hours
- Public Hostname: The complete URL you want to secure, e.g. `subdomain.domain.com/path`, `domain.com`, `subdomain.domain.com`
- Access Policies: Add both the policies we just added, with allow-emails ordered above block-all
- I left everything else as defaults
- Next -> Next -> Save

## References

- [Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [Traefik Helm Chart](https://github.com/traefik/traefik-helm-chart)
- [IngressRoute Documentation](https://doc.traefik.io/traefik/routing/providers/kubernetes-crd/)
- [Origin CA Issuer](https://github.com/cloudflare/origin-ca-issuer)
- [Cloudflare Origin CA](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/)
