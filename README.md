# Overleaf Compose

Use este compose no outro PC para subir Overleaf com MongoDB e Redis na mesma rede Docker.

1. Copie `.env.example` para `.env`.
2. Troque `OVERLEAF_IMAGE` pela imagem que voce publicou no GHCR.
3. Suba os containers.

```bash
cp .env.example .env
docker compose up -d
```

Depois acesse:

```text
http://localhost:8082
```

Se o acesso for por outro computador, ajuste `OVERLEAF_SITE_URL` no `.env`, por exemplo:

```text
OVERLEAF_SITE_URL=http://IP_DO_SERVIDOR:8082
```

Os dados ficam nos volumes Docker:

- `overleaf-compose_mongo-data`
- `overleaf-compose_redis-data`
- `overleaf-compose_overleaf-data`

Para ver logs:

```bash
docker compose logs -f sharelatex
```
