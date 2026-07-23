# qdrant-service

A standalone, in-memory Qdrant image and Compose definition. The storage tmpfs means collections are deleted when the container is recreated or stopped. Snapshots are also ephemeral because they are not mounted to a host volume.

## First run

```bash
cp config/qdrant.secrets.env.example config/qdrant.secrets.env
$EDITOR config/qdrant.secrets.env
podman compose -f compose.yml config
podman compose -f compose.yml up -d --build
curl -fsS -H "api-key: $(sed -n 's/^QDRANT__SERVICE__API_KEY=//p' config/qdrant.secrets.env)" http://127.0.0.1:6333/readyz
```

## Apps Catalog integration

Add this repository as `services/qdrant` in Apps Catalog (a Git submodule is suitable). Apply the replacement blocks in the integration instructions. Apps Catalog connects internally at `http://qdrant:6333`; it must not use `localhost`.
