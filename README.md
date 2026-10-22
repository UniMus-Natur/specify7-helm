# specify7-helm

Generic Helm chart for deploying [Specify 7](https://github.com/specify/specify7) on Kubernetes.

This chart covers the Specify application stack only: backend, static assets, Celery worker, asset server, report runner, MariaDB, and Redis.

## Quick start

```bash
helm dependency build charts/specify7
helm install my-specify ./charts/specify7 \
  --set ingress.enabled=true \
  --set ingress.hosts[0].host=specify.example.org
```

See [charts/specify7/values.yaml](charts/specify7/values.yaml) and [values-example.yaml](values-example.yaml).

## Layout

```
charts/specify7/     # Helm chart
values-example.yaml  # Annotated example overlay (no secrets)
```

## Extension points

Umbrella charts (or sibling releases) can allow extra clients through:

- `networkPolicy.extraMariaDbClients` — extra `podSelector` label maps for MariaDB
- `networkPolicy.extraAssetServerClients` — same for the asset server internal port

Alternatively, ship additional `NetworkPolicy` resources that select the same pods; Kubernetes ORs ingress rules across policies.

## Versioning

Chart semver lives in `charts/specify7/Chart.yaml`. Prefer publishing OCI packages (e.g. `oci://ghcr.io/unimus-natur/charts/specify7`) and pinning from consumers.
