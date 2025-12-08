For setting up a new cluster, read the [[Setup|Setup]] guide.  

For setting up centralized logging, read the [[Observability|Observability]] guide.  

For exposing apps to the open internet (please be careful) read the [[Exposing Hosted Applications|Exposing-Hosted-Applications]] guide.  

## Decision Log

### 2025.12.08

#### Flux

I'd been running into an issue with ArgoCD where my apps would get stuck in infinite sync loops. Rather than continue to pull my hair out trying to work out how to use progressive sync and wave ordering, I decided to evaluate Flux.

Flux is all command line based but achieves the same result as ArgoCD - gitops management of a cluster. I've been having a much better experience with it so far since it allows you to directly declare dependencies via the `dependsOn` attribute.  

All wiki pages have been updated to reflect this shift.

### 2025.12.03

#### Namespace Oriented ArgoCD Applications - [f95b898](https://github.com/FailureToLoad/homelab-cluster/commit/f95b8981384398c45b7a39c9e67cc650ccd5fe3c)

I was getting frustrated with having a meta app (bootstrap) in my ArgoCD applications list since it was constantly being synced in the wrong order.

I sat down and worked through a thought experiment of moving to a namespace oriented structure, where each app in ArgoCD would represent a namespace instead of a service or application. Late night motivation turned into an ungodly nightmare of a commit but eventually I got it correct. I prefer this structure a lot, its nice to click on a namespace to see all of the components that make it up and the order they'll deploy in.  

Going from app of apps to an application set also involved setting up a [ProgressiveSync](https://argo-cd.readthedocs.io/en/latest/operator-manual/applicationset/Progressive-Syncs/). I first reorganized the cluster directory with the following intent.  

|Tier| Folder   | Purpose                                |
|----|----------|----------------------------------------|
| 1  | platform | Foundational components of the cluster |
| 2  | core     | Shared services and infrastructure     |
| 3  | observe  | Metrics, logging, and alerts           |
| 4  | app      | Personal projects                      |

Within the cluster-appset.yaml I set up git generators for each directory so I could assign a tier value to each generated app. I then added a rolling sync to deploy the namespaces in dependency order.  

I still need to work out renaming the namespaces within the cluster to align to their tier. Its confusing for everything to be core, I'd want cilium and external secrets to be in platform-cilium and platform-secrets namespaces.  

I also would NOT recommend doing this change with an already established cluster, it was not fun.