# GitOps

## How to register an application (ArgoCD)

Assume `argocd_namespace` contains the namespace for your ArgoCD deployment,
and `manifest` contains the path relative to your working directory to the
`kind: Application` manifest.

```sh
oc apply -n $argocd_namespace -f $manifest
```

Example: Deploy postgres to Group 12's ArgoCD instance:
```sh
oc apply -n group12-slowmill-argocd -f argocd/postgres-dev-deploy.yaml
```

This repository contains a `flake.nix` file with a development shell that
provides a pinned version of the Openshift CLI. It can be used with `nix
develop -c $SHELL`.

## Useful links

- <https://inholland-minor.openshift.eu/topology/ns/group12-slowmill-dev>
- <https://argo-service-server-group12-slowmill-argocd.apps.inholland-minor.openshift.eu/applications>
- <https://grafana-route-group12-slowmill-grafana.apps.inholland-minor.openshift.eu/>

## Runbooks

- [GHCR image pull secret](docs/runbooks/ghcr-pull-secret.md): how the
  cluster pulls the private images, and how to rotate the token.
