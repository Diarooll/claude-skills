---
name: "seguranca-ci-devsecops"
description: "Pipeline de CI/CD seguro (GitHub Actions): lint, testes de segurança, auditoria de dependências, SAST, segredos, scan de imagem e deploy protegido. Use ao montar ou revisar CI de qualquer projeto."
---

# CI/CD seguro (DevSecOps)

Use ao criar ou revisar o pipeline de qualquer projeto. Os exemplos usam GitHub Actions; adapte para GitLab CI, Bitbucket ou outro. Explique em português simples o que cada etapa faz. Prefira ferramentas grátis e confira os limites do plano (minutos do Actions, recursos pagos em repo privado).

## Ideia central
Toda mudança passa por um pull request, o pipeline roda sozinho e **o merge é bloqueado se alguma etapa falhar**. Segurança vira uma etapa automática, não uma revisão no fim.

## Etapas do pipeline (em todo pull request)
1. **Lint e formatação** (ex.: Ruff para Python, ESLint, Checkstyle). Barato e pega erro bobo.
2. **Testes**, incluindo os testes de segurança (ver abaixo).
3. **Auditoria de dependências**: `pip-audit` (Python), `npm audit --audit-level=high` (Node), OWASP Dependency-Check (Java). Falha alta bloqueia.
4. **SAST (análise estática)**: Semgrep CE (grátis, `semgrep scan --config auto --error`). CodeQL é grátis em repo público; em repo privado costuma exigir plano pago do GitHub.
5. **Busca de segredos**: Gitleaks ou TruffleHog rodando no CI. Ative também secret scanning e push protection do GitHub quando o plano permitir.
6. **Scan de imagem** (se houver Docker): build da imagem e Trivy com falha em `HIGH,CRITICAL`.
7. **Checagem de configuração do framework** (ex.: `python manage.py check --deploy` no Django) no job que prepara produção.
8. **Opcional, antes de abrir ao público**: DAST com OWASP ZAP baseline contra o ambiente de teste.

## Testes de segurança genéricos (escreva para cada recurso protegido)
São padrões, não testes de um app específico. Para cada rota ou recurso:
- **Sem login** → 401.
- **Usuário A acessando recurso do usuário B** (trocar o id na URL) → 403 ou 404.
- **Papel sem permissão** (ex.: membro tentando ação de admin) → 403.
- **Recurso pago com plano grátis** → 403.
- **Mass assignment**: mandar `role`, `plan`, `is_admin`, `owner_id` no corpo → campo ignorado ou 422, e nada muda no banco.
- **Entrada inválida ou maliciosa** (tipo errado, texto gigante, `' OR 1=1 --`, `<script>`) → 400/422, sem erro 500 e sem executar nada.
- **Rate limit**: passar do limite no login → 429.
- **Token de uso único** (convite, reset): reutilizar ou usar vencido → recusado.
- **Resposta não vaza dado**: erros não mostram stack trace, e o JSON de saída não inclui hash de senha, tokens ou campos internos.

## Segurança do próprio pipeline
1. **Permissões mínimas** no topo do workflow: `permissions: contents: read`; dê mais só ao job que precisa.
2. **Actions fixadas por SHA** (`uses: actions/checkout@<sha>`) em vez de tag solta; mantenha atualizadas com Dependabot (`package-ecosystem: github-actions`).
3. **Segredos só no job de deploy**, dentro de um *environment* do GitHub com aprovação obrigatória para produção. Jobs de pull request não recebem segredos de produção.
4. **Nunca `pull_request_target` com checkout do código do PR** (roda código de fora com acesso a segredos).
5. **Evite injeção no `run`**: não cole `${{ github.event.pull_request.title }}` e similares direto no shell; passe por variável de ambiente.
6. **Proteção da branch principal**: PR obrigatório, checks obrigatórios passando, pelo menos uma revisão, sem push direto e sem force push.
7. **2FA obrigatório** para todos com acesso ao repositório e à plataforma de deploy.

## Exemplo base (Python; adapte a stack)
```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4        # fixe por SHA
        with: { fetch-depth: 0 }
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -r requirements.txt ruff pip-audit semgrep pytest
      - run: ruff check . && ruff format --check .
      - run: pytest
      - run: pip-audit
      - run: semgrep scan --config auto --error
      - name: Gitleaks
        run: docker run --rm -v "$PWD:/repo" zricethezav/gitleaks:latest detect --source /repo --no-banner
```
Se houver Docker, adicione um job com build da imagem e Trivy. O deploy fica em outro workflow ou job, com `environment: production` e aprovação manual.

## Ordem sugerida (orçamento curto)
1. Primeiro commit: proteção da branch, lint, testes, `pip-audit`/`npm audit`, Gitleaks, Dependabot.
2. Antes do primeiro usuário real: Semgrep, Trivy, checagem de deploy do framework, environment de produção com aprovação.
3. Antes de abrir ao público ou receber pagamento: ZAP baseline e revisão de segurança humana.

## Pronto quando
- [ ] Merge na branch principal exige PR e checks passando.
- [ ] Pipeline roda lint, testes, auditoria de dependências, SAST e busca de segredos.
- [ ] Cada recurso protegido tem os testes negativos acima.
- [ ] Workflow com `permissions` mínimas e actions fixadas.
- [ ] Segredos de produção só no job de deploy, com aprovação.
- [ ] Resumo ao usuário: o que está automatizado e o que ainda é manual.