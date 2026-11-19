# Checklist de auditoria

Para cada item: o que procurar e onde. As buscas são pontos de partida; confirme lendo o código ao redor.

## 1. Segredos e configuração
- Chaves, tokens e senhas no código, em testes, em config versionada e no **histórico do git** (`git log -p -S "sk_live"`, `git log -p -G "(api[_-]?key|secret|password|token)\s*[:=]"`, ou `gitleaks detect`).
- `.env` versionado (`git ls-files | grep -E '(^|/)\.env'`) ou fora do `.gitignore`.
- Segredos em variáveis que vão para o navegador: `NEXT_PUBLIC_*`, `VITE_*`, `REACT_APP_*`, `EXPO_PUBLIC_*`, ou importados em código do cliente.
- **Chamadas a APIs pagas ou privadas direto do front** (OpenAI/Anthropic, gateway de pagamento com chave secreta, e-mail, banco com chave admin): devem passar por um endpoint do back-end que autentica o usuário e aplica limites.
- Debug ligado em produção, chave padrão do framework, `ALLOWED_HOSTS = ['*']`, docs da API abertas (`/docs`, Swagger, Actuator), source maps públicos.
- CORS `*` ou que reflete qualquer `Origin`, principalmente com `allow_credentials`.

## 2. Autorização e acesso a dados
- Liste TODA rota e confira: exige autenticação? Confere papel? Filtra pelo dono/tenant? Procure rotas sem decorator/dependência de auth, e controllers fora do padrão do resto do projeto.
- **IDOR:** busca por id sem filtro de dono (`get(id=...)`, `findById(id)`, `session.get(Model, id)`, `.eq('id', id)` sem `user_id`), em leitura, edição, exclusão, download e exportação.
- Multi-tenant: `tenant_id`/`org_id` vindo do corpo ou da URL em vez da sessão.
- **Mass assignment:** objeto da requisição salvo inteiro (`Model(**data)`, `serializer` com `fields = '__all__'`, `@RequestBody Entity`, `update(req.body)`); campos `role`, `is_admin`, `plan`, `balance`, `price`, `owner_id`, `status`, `verified` aceitos do cliente.
- Checagem de permissão só no front (botão escondido) sem equivalente no servidor.
- **PostgreSQL/Supabase:** tabelas sensíveis sem RLS, policies `using (true)`, `update` sem `with check`, views sem `security_invoker`, funções `security definer`; sem RLS, todo acesso passa por uma camada que filtra pelo dono.
- Uso de cliente admin/`service_role`/Admin SDK/superusuário do banco em caminhos acionados pelo usuário sem checar permissão antes.
- Usuário do banco da aplicação com privilégios demais (superuser, `DROP`, dono do schema).
- Ações em lote e endpoints de admin.

## 3. Autenticação e sessão
- Hash de senha: Argon2id/bcrypt (ou o do framework/provedor). Achado se houver MD5, SHA sem sal, AES ou texto puro.
- Política de senha (mínimo 12, sem limite baixo de tamanho); MFA disponível para admin.
- Cookies: `Secure`, `HttpOnly`, `SameSite`. Token em `localStorage` é achado.
- JWT: algoritmo fixado (sem `none`), assinatura verificada, `exp` curto, `aud`/`iss` conferidos, segredo forte vindo do ambiente, nada sensível no payload, refresh com rotação/revogação.
- Reset de senha e link mágico: token aleatório, uso único, expira, guardado como hash; reset encerra outras sessões.
- **Ações sensíveis** (trocar e-mail, senha, MFA, dados de recebimento, excluir conta) pedem reautenticação; troca de e-mail confirma pelos dois e-mails e avisa o antigo. Link por e-mail não deve ser a única barreira para essas ações.
- Rate limit em login, cadastro, reset, verificação de MFA e reenvio de e-mail. Mensagens que revelam se o e-mail existe (enumeração).
- OAuth: `state`, PKCE, redirect URIs exatas; vincular conta social só com e-mail verificado.

## 4. Entrada e saída
- SQL/NoSQL/comandos: concatenação ou f-string em query (`f"SELECT`, `+ " WHERE`, `.raw(`, `.extra(`, `text(f"`, `createNativeQuery(` com concatenação, `$where`), `subprocess` com `shell=True`, `os.system`, `exec`/`eval`.
- Validação por lista do que é permitido (Pydantic, serializers, Bean Validation, Zod) em toda entrada, incluindo query string e headers usados.
- XSS: `dangerouslySetInnerHTML`, `innerHTML`, `v-html`, `|safe`, `mark_safe`, `th:utext`, markdown renderizado sem sanitizar; CSP ausente ou com `unsafe-inline` desnecessário.
- CSRF: requisições que mudam estado com cookie de sessão sem token (`@csrf_exempt`, `csrf().disable()` com sessão).
- Upload: tipo verificado só pela extensão, sem limite de tamanho, nome original usado no caminho, arquivo servido da pasta pública ou do mesmo domínio, SVG/HTML aceitos.
- SSRF: servidor buscando URL informada pelo usuário sem bloquear IPs internos/metadados.
- Open redirect em `next`/`redirect`/`returnUrl`.
- Path traversal: nome de arquivo do usuário em `open()`, `send_file`, `Paths.get`.
- Desserialização insegura: `pickle.loads`, `yaml.load` sem `SafeLoader`, `ObjectInputStream`.
- Erros: stack trace, SQL, caminhos ou versões devolvidos ao cliente; handler global de exceções ausente.

## 5. Pagamentos e webhooks
- Webhook verifica assinatura com o segredo do provedor (ex.: `stripe.Webhook.construct_event`), usando o corpo bruto; rejeita evento antigo; processa de forma idempotente (mesmo evento duas vezes).
- **Acesso liberado só depois de confirmar no servidor:** pela assinatura verificada do webhook ou consultando a API do gateway com o id do pagamento. Nunca pelo redirecionamento de "sucesso", por `status`/`email` vindos do cliente ou de payload sem assinatura.
- Preço, plano, cupom e quantidade calculados no servidor.
- Endpoint de webhook sem autenticação de usuário é normal; sem verificação de assinatura é achado. URL difícil de adivinhar ajuda pouco e não substitui a assinatura.
- Dados de cartão nunca passam pelo servidor do app (checkout/elements do provedor).
- Condições de corrida: cupom/saldo usados duas vezes, limite de plano furado (falta de transação, `UNIQUE` ou chave de idempotência).

## 6. LLM e IA (se houver)
- Prompt de sistema separado da entrada do usuário (papéis `system`/`user`), sem concatenar texto do usuário dentro das instruções.
- Conteúdo de fora (arquivos, páginas, e-mails, mensagens de outros usuários) tratado como dado não confiável (prompt injection indireto).
- Contexto do modelo só com dados do usuário atual; nenhum segredo no prompt; prompt de sistema tratado como possível de vazar.
- Ferramentas (tools/function calling) passam pela mesma autorização das rotas, com o id do usuário vindo da sessão; ações sensíveis pedem confirmação.
- Saída do modelo renderizada como texto/sanitizada; nunca executada como código, SQL ou comando sem validação; imagens/links de markdown com domínios limitados (evita vazamento por URL).
- Limite de uso e de custo por usuário e por plano; `max_tokens` definido; alerta de gasto no provedor.

## 7. Dependências, infraestrutura e custo
- Dependências com CVE: `pip-audit`, `npm audit --omit=dev`, `mvn org.owasp:dependency-check-maven:check`, `osv-scanner`. Lockfile versionado.
- Dependabot/Renovate, SAST (Semgrep, CodeQL) e secret scanning no CI; Actions com `permissions` mínimas.
- HTTPS obrigatório com HSTS; headers: CSP, `X-Content-Type-Options`, `frame-ancestors`/`X-Frame-Options`, `Referrer-Policy`.
- Banco não exposto publicamente; buckets privados com URLs assinadas.
- Limites e alertas de gasto em nuvem e APIs de IA; rate limit em endpoints caros.
- Logs de eventos de segurança (login, falhas, mudança de permissão, exportação, exclusão) sem senha, token ou dado sensível; ferramenta de erros com remoção de dados sensíveis.
- Backup existente e testado (marcar como "não verificável" se depender do painel).
