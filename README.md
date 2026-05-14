# Overleaf Compose

Compose para subir uma instancia do Overleaf Community Edition com MongoDB,
Redis e uma imagem customizada com ABNTeX.

Imagem padrao:

```text
ghcr.io/edivancarvalho1/sharelatex-abntex:6.1.2
```

## Pre-requisitos

- Docker instalado e em execucao.
- Docker Compose disponivel pelo comando `docker compose`.
- Acesso ao GitHub Container Registry, caso a imagem configurada seja privada.

## Como instalar

1. Copie o arquivo de exemplo:

```bash
cp .env.example .env
```

No Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

2. Confira as variaveis no `.env`:

```text
OVERLEAF_IMAGE=ghcr.io/edivancarvalho1/sharelatex-abntex:6.1.2
OVERLEAF_PORT=8082
OVERLEAF_SITE_URL=http://localhost:8082
OVERLEAF_APP_NAME=Overleaf Instance
```

Se o acesso for por outro computador na rede, troque `OVERLEAF_SITE_URL` para o
IP ou dominio do servidor:

```text
OVERLEAF_SITE_URL=http://IP_DO_SERVIDOR:8082
```

3. Suba os containers:

```bash
docker compose up -d
```

4. Verifique se os servicos estao rodando:

```bash
docker compose ps
```

O servico `sharelatex` deve aparecer como `Up`, com a porta `8082` publicada.

## Primeiro acesso

No primeiro acesso, nao entre apenas na raiz do site. Acesse a pagina
`/launchpad` para criar o primeiro usuario administrador:

```text
http://localhost:8082/launchpad
```

Se estiver usando outro IP ou dominio, mantenha o mesmo caminho:

```text
http://IP_DO_SERVIDOR:8082/launchpad
```

Depois de criar o primeiro usuario, o acesso normal fica em:

```text
http://localhost:8082
```

## Logs

Para acompanhar os logs do Overleaf:

```bash
docker compose logs -f sharelatex
```

Para ver logs de todos os servicos:

```bash
docker compose logs -f
```

## Parar e iniciar novamente

Para parar sem apagar dados:

```bash
docker compose down
```

Para iniciar novamente:

```bash
docker compose up -d
```

## Dados persistentes

Os dados ficam em pastas locais dentro deste projeto:

- `data/mongo`
- `data/redis`
- `data/overleaf`

Nao remova a pasta `data` se quiser manter usuarios, projetos e arquivos.
