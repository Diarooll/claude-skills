---
name: seguranca-saas-dev
description: Segurança durante o desenvolvimento do SaaS: auth, MFA, RBAC, rate limit, HTTPS, senhas, segredos, logs, backup, LGPD. Use ao criar ou alterar login, rotas, banco, upload, PDF, IA ou deploy.
---

# Segurança no desenvolvimento do SaaS

Use esta skill enquanto CONSTRÓI. Para auditar um código já pronto, use `security-audit` (pasta `seguranca/`) e `auditoria-lgpd`, se estiverem instaladas.

## Contexto do projeto (ajuste se mudar)
- SaaS B2C brasileiro de finanças da casa (solteiros, casais, famílias, repúblicas). Guarda dados financeiros e pessoais: tratar tudo como sensível.
- Dono é estudante e fundador solo, orçamento curto: prefira o que é grátis e já vem no framework. Explique em português simples e curto o porquê de cada decisão de segurança.
- Stack possível: FastAPI, Django ou Spring Boot, com PostgreSQL. Descubra a stack real lendo o repo antes de aplicar as receitas. Sem Node, a menos que o repo já use.
- Planos: Grátis, Pro (IA lê fatura e gera PDF pré-IR) e Max (Open Finance, adiado). A V1 é protótipo web sem IA, pagamento ou bancos.

## Regras de trabalho
1. Antes de qualquer feature sensível (login, rota, tabela, upload, PDF, IA, deploy), responda em uma linha: quem pode acessar, quais dados envolve, onde ficam os segredos.
2. Use o recurso do framework antes de escrever código próprio. Nunca invente criptografia, hash de senha ou sistema de sessão.
3. Nunca escreva segredo real no código, em exemplo, em teste ou em log. Use variável de ambiente e `.env.example`; confirme que `.env` está no `.gitignore`.
4. Segurança é checada no back-end. Esconder botão no front não protege nada.
5. Ao terminar, rode a seção "Pronto quando" e diga ao usuário o que ficou pendente.

## Receitas por tema

**Senhas.** Guarde só o hash (Argon2 ou bcrypt), nunca a senha nem AES. Django já faz por padrão; Spring: `BCryptPasswordEncoder`; FastAPI: `pwdlib` ou `argon2-cffi`. Mínimo de 12 caracteres; tamanho vale mais que regra de símbolo. AES (de preferência AES-GCM) só para dado que precisa ser lido de volta, com a chave fora do código.

**Sessão e tokens.** Cookie `HttpOnly`, `Secure`, `SameSite`; expiração curta; logout invalida; refresh token com rotação. Não guarde token em `localStorage`.

**MFA.** TOTP (app autenticador): `pyotp`/`django-otp`, ou Keycloak no Spring. Exige códigos de recuperação, segredo guardado criptografado e rate limit na verificação. Para produção prefira solução pronta; para aprender, pode fazer na mão. Obrigatório para admin, opcional para usuário comum.

**Autorização (RBAC + dono do dado).** Papéis (admin, membro, leitor) checados em toda rota: Django groups/permissions, FastAPI `Depends(require_role(...))`, Spring `@PreAuthorize`. Além do papel, filtre SEMPRE pelo dono (usuário/casa) para evitar IDOR: o usuário A não pode abrir `/despesas/123` do B. Row Level Security do PostgreSQL é uma segunda camada opcional. Todo recurso novo ganha um teste negativo (A tentando acessar dado de B deve dar 403/404).

**Entrada e saída.** Valide com Pydantic, serializers ou Bean Validation. SQL só via ORM ou query parametrizada, nunca concatenando texto. Escape de saída contra XSS; CSRF quando usar cookie de sessão. Upload: limitar tamanho, tipo e nome do arquivo, e não executar nada do que foi enviado.

**Rate limit (via middleware).** Aplicar em login, cadastro, reset de senha, MFA e endpoints caros (IA, PDF). FastAPI: `slowapi`; Django: throttling do DRF ou `django-ratelimit`; Spring: Bucket4j em um filter. Resposta 429. Cloudflare na frente reforça.

**HTTPS/TLS.** Em produção só HTTPS, com redirecionamento e HSTS; o certificado vem da hospedagem, do Cloudflare ou do Let's Encrypt. Não implementar TLS no app.

**Headers e CORS.** `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `frame-ancestors`. CORS com lista explícita de origens; nunca `*` junto com credenciais.

**Dados sensíveis.** Colete o mínimo. Campos muito sensíveis (ex.: tokens de terceiros) criptografados em repouso. Nunca logar senha, token, CPF ou valores financeiros; mascarar. PDF pré-IR: gerar só para o dono autenticado, link que expira, sem cache público.

**Segredos.** Variáveis de ambiente ou cofre (Doppler, Vault, secrets da hospedagem). Nunca no repo, no front ou em log. Ativar secret scanning e push protection no GitHub. Se vazar: revogar e rotacionar a chave na hora, apagar do histórico não basta.

**Logs e auditoria.** Registrar login, falhas, mudança de permissão, exportação de PDF e exclusão de conta, sem dado sensível. Sentry para erros.

**Dependências.** Rodar `pip-audit` (Python), `mvn dependency-check` (Java) ou `npm audit` (se houver front com npm). Ativar Dependabot. Versões fixadas.

**WAF e proteção de borda.** Cloudflare (plano grátis) na frente antes de abrir ao público.

**Backup.** Backup automático do PostgreSQL e teste de restauração pelo menos uma vez. Backup nunca testado não conta.

**LGPD básica.** Definir a base legal de cada dado; consentimento claro; exportar e excluir os dados do usuário; política de privacidade; plano de aviso de incidente. Se a IA do plano Pro enviar fatura a provedor externo, avisar o usuário e checar transferência internacional. Open Finance (Max) só após revisão de segurança e jurídica. Para análise completa, usar `auditoria-lgpd`.

**Features com IA.** Texto de fatura ou PDF é entrada não confiável (prompt injection). A IA só acessa dados do usuário atual, não executa ações sensíveis sozinha, e há limite de custo e de uso por usuário.

## Ordem sugerida (orçamento curto)
1. Agora, de graça: hash de senha do framework, HTTPS, `.env`, validação de entrada, RBAC + dono do dado, rate limit de login, `.gitignore`, secret scanning.
2. Antes de clientes reais: Cloudflare, Sentry, backup testado, headers, auditoria de dependências, LGPD básica, MFA para admin.
3. Antes de pagamento, IA e bancos: revisão com `security-audit` e `auditoria-lgpd`, MFA para usuários, revisão jurídica do Open Finance.

## Pronto quando
- [ ] Rotas novas exigem login e papel, e há teste negativo de acesso a dado de outro usuário.
- [ ] `git grep` não acha chave, senha ou token no código.
- [ ] Login e endpoints caros devolvem 429 ao passar do limite.
- [ ] Nenhum log contém senha, token ou valor financeiro.
- [ ] Dependências auditadas sem falha alta aberta.
- [ ] Resumo ao usuário: o que foi protegido, o que ficou pendente e por quê.
