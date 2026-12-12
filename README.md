# GitOps

This is the GitOps repository for the Energy Efficiency Optimisation (EEO) team
for the SlowMill project.

This repo contains declarative manifests for deploying EEO Team's microservices
to a k8s environment. The current target environment is OKD.

The university cluster makes use of [opr-paas](https://github.com/belastingdienst/opr-paas),
and a bootstrap capability is used within the cluster to apply the manifests in
the root of the repository. In our case, it is a kustomization file which
points to Argo CD Application manifests in the `./argocd` directory, one per
namespace.

## Project structure

```
gitops/
├─ docs/runbooks/               # documentation and runbooks
├─ argocd/                      # Argo CD Applications, one per namespace
├─ deploy/
│  ├─ base/                     # base Kubernetes manifests (Deployments, Services, etc.)
│  ├─ overlays/                 # environment overlays (e.g. dev)
│  └─ shared/                   # manifests shared across environments (e.g. sealed secrets)
├─ kustomization.yaml           # root Kustomization, entry point for paas-bootstrap
└─ README.md
```

## Useful links

- <https://inholland-minor.openshift.eu/topology/ns/group12-slowmill-dev>
- <https://grafana-route-group12-slowmill-grafana.apps.inholland-minor.openshift.eu/>

## Runbooks

- [GHCR image pull secret](docs/runbooks/ghcr-pull-secret.md): how the
  cluster pulls the private images, and how to rotate the token.
