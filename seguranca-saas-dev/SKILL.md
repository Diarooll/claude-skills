---
name: seguranca-saas-dev
description: Segurança durante o desenvolvimento de qualquer SaaS: auth, MFA, RBAC, rate limit, HTTPS, senhas, segredos, logs, backup, LGPD. Use ao criar ou alterar login, rotas, banco, upload, IA ou deploy.
---

# Segurança no desenvolvimento de SaaS

Use esta skill enquanto CONSTRÓI qualquer SaaS. Para auditar um código já pronto, use `security-audit` e `auditoria-lgpd`, se estiverem instaladas.

## Como adaptar ao projeto
- Antes de aplicar qualquer receita, leia o repo (e o `CLAUDE.md`, se houver) e descubra: stack (linguagem, framework, banco, hospedagem), quem usa (pessoas ou empresas), que tipo de dado guarda e se há usuários no Brasil.
- Classifique os dados: público, pessoal, sensível (financeiro, saúde, documentos, crianças). Quanto mais sensível, mais rígido o nível abaixo. Em dúvida, trate como sensível.
- Contexto do projeto que estiver no `CLAUDE.md` ou no pedido do usuário vale mais que os exemplos desta skill. Os exemplos de ferramenta são sugestões: use o equivalente da stack real.
- Por padrão, o dono é fundador solo com orçamento curto: prefira o que é grátis e já vem no framework. Explique em português simples e curto o porquê de cada decisão de segurança.

## 5 princípios (valem para tudo)
1. **Superfície mínima.** Quanto menos código, rota e serviço exposto, menos para atacar. Toda entrada do usuário é tratada como hostil. Todo endpoint da API exige autenticação, salvo os públicos de propósito (e esses ficam listados). Armazenamento (S3 e similares) nunca público: use URLs assinadas e com validade. Remova o que não é usado (rotas, portas, contas, dependências).
2. **Menor privilégio.** Cada usuário, serviço, token e chave tem só a permissão necessária. Usuário do banco da aplicação sem `DROP` e sem acesso a outros schemas; chaves de API com escopo mínimo; funcionários só veem o que precisam. Assim, um componente invadido causa dano limitado.
3. **Defaults seguros.** O caminho padrão é o seguro: tudo fechado até ser aberto, 2FA obrigatório para a equipe, confirmação explícita em ação destrutiva (excluir conta, apagar dados), novo recurso nasce privado.
4. **Criptografia que já existe.** Nunca invente criptografia, hash de senha ou sessão. Use bibliotecas e padrões consagrados do framework.
5. **Atualização rápida.** Dependências monitoradas automaticamente (Dependabot) e análise estática (SAST: SonarQube, Semgrep ou CodeQL) rodando durante o desenvolvimento, não só no fim.

## Regras de trabalho
1. Antes de qualquer feature sensível (login, rota, tabela, upload, IA, pagamento, deploy), responda em uma linha: quem pode acessar, quais dados envolve, onde ficam os segredos.
2. Use o recurso do framework antes de escrever código próprio.
3. Nunca escreva segredo real no código, em exemplo, em teste ou em log. Use variável de ambiente e `.env.example`; confirme que `.env` está no `.gitignore`.
4. Segurança é checada no back-end. Esconder botão no front não protege nada.
5. Ao terminar, rode a seção "Pronto quando" e diga ao usuário o que ficou pendente.

## Receitas por tema

**Senhas.** Guarde só o hash (Argon2 ou bcrypt), nunca a senha nem AES. Exemplos: Django já faz por padrão; Spring `BCryptPasswordEncoder`; FastAPI `pwdlib` ou `argon2-cffi`. Mínimo de 12 caracteres; tamanho vale mais que regra de símbolo. AES (de preferência AES-GCM) só para dado que precisa ser lido de volta, com a chave fora do código.

**Sessão e tokens.** Cookie `HttpOnly`, `Secure`, `SameSite`; expiração curta; logout invalida; refresh token com rotação. Não guarde token em `localStorage`.

**MFA.** TOTP (app autenticador): `pyotp`/`django-otp`, Keycloak ou provedor de identidade. Exige códigos de recuperação, segredo guardado criptografado e rate limit na verificação. Para produção prefira solução pronta; para aprender, pode fazer na mão. Obrigatório para admin e equipe, opcional para usuário comum (ou obrigatório se o dado for muito sensível).

**Autorização (RBAC + dono do dado).** Papéis (admin, membro, leitor) checados em toda rota: Django groups/permissions, FastAPI `Depends(require_role(...))`, Spring `@PreAuthorize`, ou o equivalente da stack. Além do papel, filtre SEMPRE pelo dono (usuário, conta ou organização) para evitar IDOR: o usuário A não pode abrir `/recurso/123` do B. Em SaaS multi-tenant, todo acesso a dados leva o id do tenant. Row Level Security do PostgreSQL é uma segunda camada opcional. Todo recurso novo ganha um teste negativo (A tentando acessar dado de B deve dar 403/404).

**Entrada e saída.** Valide com Pydantic, serializers, Bean Validation ou equivalente. SQL só via ORM ou query parametrizada, nunca concatenando texto. Escape de saída contra XSS; CSRF quando usar cookie de sessão. Upload: limitar tamanho, tipo e nome do arquivo, e não executar nada do que foi enviado.

**Rate limit (via middleware).** Aplicar em login, cadastro, reset de senha, MFA e endpoints caros (IA, relatórios, exportações). Exemplos: `slowapi` (FastAPI), throttling do DRF ou `django-ratelimit`, Bucket4j (Spring). Resposta 429. WAF/CDN na frente reforça.

**HTTPS/TLS.** Em produção só HTTPS, com redirecionamento e HSTS; o certificado vem da hospedagem, do Cloudflare ou do Let's Encrypt. Não implementar TLS no app.

**Headers e CORS.** `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `frame-ancestors`. CORS com lista explícita de origens; nunca `*` junto com credenciais.

**Dados sensíveis.** Colete o mínimo. Campos muito sensíveis (ex.: tokens de terceiros, documentos) criptografados em repouso. Nunca logar senha, token, documento pessoal ou valores financeiros; mascarar. Links de download de arquivos do usuário expiram e só valem para o dono autenticado.

**Segredos.** Variáveis de ambiente ou cofre (GitHub Secrets, AWS Secrets Manager, Doppler, Vault). Nunca no repo, no front ou em log. Ativar secret scanning e push protection no GitHub. Se vazar: revogar e rotacionar a chave na hora, apagar do histórico não basta.

**Logs e auditoria.** Registrar login, falhas, mudança de permissão, exportação de dados e exclusão de conta, sem dado sensível. Ferramenta de erros (ex.: Sentry).

**Dependências e código.** Dependabot ligado. Auditoria no CI: `pip-audit` (Python), `mvn dependency-check` (Java), `npm audit` (se houver npm). SAST no CI. Versões fixadas.

**WAF e proteção de borda.** Cloudflare (plano grátis) ou equivalente na frente antes de abrir ao público.

**Backup.** Backup automático do banco e teste de restauração pelo menos uma vez. Backup nunca testado não conta.

**LGPD básica (usuários no Brasil).** Definir a base legal de cada dado; consentimento claro; exportar e excluir os dados do usuário; política de privacidade; plano de aviso de incidente. Se dados forem para provedor externo (IA, analytics, e-mail), avisar o usuário e checar transferência internacional. Para análise completa, usar `auditoria-lgpd`.

**Features com IA.** Texto de arquivo ou entrada do usuário é não confiável (prompt injection). A IA só acessa dados do usuário atual, não executa ações sensíveis sozinha, e há limite de custo e de uso por usuário.

**Pagamentos e integrações com terceiros.** Nunca guardar dado de cartão: usar o provedor de pagamento. Webhooks com assinatura verificada. Credenciais de integração com escopo mínimo e rotacionáveis.

## Ordem sugerida (orçamento curto)
1. Desde o primeiro commit, de graça: hash de senha do framework, HTTPS, `.env` e `.gitignore`, secret scanning, Dependabot, validação de entrada, autenticação em todos os endpoints, RBAC + dono do dado, rate limit de login.
2. Antes do primeiro cliente real: WAF/CDN, ferramenta de erros, backup testado, headers, SAST e auditoria de dependências no CI, LGPD básica, MFA para equipe e admin.
3. Antes de pagamento, IA com dados do usuário ou integrações com bancos e terceiros: revisão com `security-audit` e `auditoria-lgpd`, MFA para usuários se o dado for sensível, revisão jurídica quando houver regulação do setor.

## Pronto quando
- [ ] Rotas novas exigem login e papel, e há teste negativo de acesso a dado de outro usuário ou tenant.
- [ ] Nenhum bucket ou URL de arquivo é público sem querer.
- [ ] `git grep` não acha chave, senha ou token no código.
- [ ] Login e endpoints caros devolvem 429 ao passar do limite.
- [ ] Nenhum log contém senha, token ou valor financeiro.
- [ ] Dependências e SAST sem falha alta aberta.
- [ ] Resumo ao usuário: o que foi protegido, o que ficou pendente e por quê.
