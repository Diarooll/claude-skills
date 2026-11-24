---
name: "seguranca-docker"
description: "Segurança de Dockerfile, docker-compose e imagens: usuário não root, sem segredos na imagem, portas, limites e scan. Use ao criar ou alterar containers de qualquer app ou serviço."
---

# Segurança em Docker e containers

Use ao escrever ou revisar `Dockerfile`, `docker-compose.yml`, `.dockerignore` ou a forma de rodar containers, em qualquer linguagem. Explique em português simples o porquê de cada regra. Prefira o que é grátis.

## Antes de começar
- Descubra a stack, se o container é de desenvolvimento ou de produção, e onde ele vai rodar (máquina local, Render, Railway, Fly, AWS, Kubernetes...).
- Regra geral: em dev pode ser mais solto (hot reload, volume do código), mas nunca com segredos reais nem portas abertas para a internet. Produção segue tudo abaixo.

## Imagem (Dockerfile)
1. **Base oficial, enxuta e com versão fixada.** Ex.: `python:3.12-slim`, `eclipse-temurin:21-jre`, `node:22-alpine`. Nunca `latest`. Para máxima segurança, fixe também o digest (`@sha256:...`).
2. **Multi-stage build.** Um estágio compila/instala, o final só copia o necessário. Ferramentas de build, compiladores e gerenciadores de pacote ficam fora da imagem final.
3. **Usuário não root.** Crie um usuário sem privilégios e use `USER` antes do `CMD`. Ex.:
   ```dockerfile
   RUN useradd --create-home --uid 10001 app
   USER app
   ```
4. **Nenhum segredo na imagem.** Nunca `COPY .env`, nunca `ENV SECRET_KEY=...` nem `ARG` com senha (ficam gravados nas camadas e no histórico). Segredos entram em tempo de execução por variável de ambiente da plataforma. Se o build precisar de um segredo (ex.: pacote privado), use `RUN --mount=type=secret,id=...`.
5. **`.dockerignore` obrigatório**, com pelo menos: `.env`, `.env.*`, `.git`, `**/__pycache__`, `node_modules`, `*.pem`, `*.key`, pastas de teste e de IDE. Deixe `!.env.example` se precisar.
6. **Pacotes mínimos.** Instale só o necessário, sem `vim`, `curl` ou `sudo` na imagem final, e limpe o cache do gerenciador na mesma camada.
7. **Arquivos do app sem permissão de escrita** para o usuário do container, salvo as pastas que precisam (ex.: `/tmp`, uploads temporários).
8. **`HEALTHCHECK`** ou health check da plataforma, para reiniciar container travado.
9. **Logs em stdout/stderr**, nunca em arquivo dentro do container, e sem dados sensíveis.

## Execução (docker-compose ou plataforma)
1. **Portas.** Exponha só o que precisa. Em dev, banco e serviços internos presos ao localhost: `"127.0.0.1:5432:5432"`, nunca `"5432:5432"` aberto na rede. Em produção, banco não fica exposto à internet.
2. **Rede interna.** Serviços conversam por uma rede do compose; só o serviço web publica porta.
3. **Endurecimento:**
   ```yaml
   security_opt: ["no-new-privileges:true"]
   cap_drop: ["ALL"]
   read_only: true
   tmpfs: ["/tmp"]
   ```
   Adicione de volta só a capability realmente necessária.
4. **Nunca `privileged: true`** e nunca montar `/var/run/docker.sock` em container de app (dá controle total da máquina).
5. **Limites de recurso** (CPU e memória) para um container não derrubar os outros.
6. **Segredos em dev** vêm de um `.env` fora do Git (`env_file: .env`). Senha do banco local pode ser simples, porque o banco só existe na máquina; nunca reaproveite em produção.
7. **Volumes**: monte só pastas necessárias; nunca a home inteira nem a raiz do sistema.

## Manutenção
- **Scan de imagem** antes de publicar e no CI: Trivy (grátis) ou Docker Scout. Falha alta ou crítica bloqueia o deploy.
- **Atualização automática da imagem base** com Dependabot (`package-ecosystem: docker`) ou Renovate.
- Rebuild periódico mesmo sem mudança de código, para pegar correções da imagem base.
- Imagens privadas em registry privado; tokens do registry com escopo só de leitura onde der.

## Pronto quando
- [ ] Imagem com base oficial, slim e versão fixada, multi-stage.
- [ ] Container roda como usuário não root.
- [ ] `docker history` e a imagem não contêm `.env`, chave ou senha.
- [ ] `.dockerignore` cobre `.env`, `.git` e chaves.
- [ ] Banco e serviços internos não expostos fora do localhost/rede interna.
- [ ] Sem `privileged` e sem `docker.sock` montado.
- [ ] Trivy (ou equivalente) sem falha alta ou crítica aberta.
- [ ] Resumo ao usuário: o que foi protegido e o que ficou pendente.