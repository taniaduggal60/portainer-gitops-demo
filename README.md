# portainer-gitops-demo

Sample GitOps repository used with Portainer Business Edition.

Portainer polls `manifests/` and reconciles the Kubernetes objects defined there.

## Structure

```
manifests/
  podinfo.yaml    # Deployment + Service for the Podinfo demo app
```

## Demo flow

1. In Portainer → Applications → **Deploy from Git repository**
2. Point it at this repo, path: `manifests/`
3. Enable **GitOps updates** (polling, e.g. every 2 minutes)
4. Change `replicas` or `PODINFO_UI_MESSAGE` in `manifests/podinfo.yaml` and push
5. Within 2 minutes, Portainer re-applies the manifest automatically
