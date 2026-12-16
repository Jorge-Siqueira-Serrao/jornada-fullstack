# Evidência 01 — Dockerização

- **Data:** 15/12/2026
- **Ambiente:** Ubuntu/WSL 2 + Docker Desktop (Windows)
- **Diretório:** `~/jornada-fullstack`

## Comandos executados

```bash
docker build -t jornada-fullstack:v1 .
docker images
docker run -d --name jornada-web -p 127.0.0.1:18081:80 jornada-fullstack:v1
docker ps
docker logs jornada-web
curl -I http://localhost:18081
docker stop jornada-web
docker ps -a
docker start jornada-web
curl -I http://localhost:18081´´´

### Como salvar e avançar:
1. Cole o texto no `nano`, pressione **`Ctrl + O`**, **`Enter`** para gravar e **`Ctrl + X`** para sair[cite: 2, 10].
2. Confira o arquivo com `cat evidencias/01-docker.md` e siga para a **Etapa 2 — GitHub** (criar o repositório público `jornada-fullstack` vazio no navegador e rodar `git init -b main`)[cite: 2].

