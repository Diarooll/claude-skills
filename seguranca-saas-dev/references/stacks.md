# Armadilhas por stack

Leia só a seção da stack do projeto. Se a stack não estiver aqui, aplique os mesmos tipos de checagem com o recurso equivalente.

## Supabase (e apps do Lovable, Bolt, v0 que usam Supabase)
A chave `anon` (ou `publishable`) fica no front-end e é pública por definição. **Quem protege os dados é o RLS, não a chave.** Sem RLS, qualquer pessoa com a chave lê e altera a tabela inteira pela API.
- RLS ligado em TODA tabela do schema `public`, inclusive as criadas depois. Tabela sem policy com RLS ligado = ninguém acessa (seguro); tabela com RLS desligado = todo mundo acessa.
- Policies separadas para `select`, `insert`, `update`, `delete`, usando `auth.uid()` (ex.: `using (auth.uid() = user_id)`). Em `update`, use `using` E `with check`, senão o usuário pode trocar o `user_id` da linha para o de outra pessoa.
- Não confie em dados de `user_metadata` / `raw_user_meta_data` para permissão: o próprio usuário consegue editá-los. Papel fica em tabela própria protegida ou em `app_metadata`.
- A chave `service_role` (ou `secret`) ignora o RLS: só no servidor (edge function, back-end), nunca no front, no repo ou no Lovable em código do cliente.
- Views ignoram o RLS por padrão: crie com `security_invoker = true`. Funções `security definer` também ignoram: evite ou confira o usuário dentro delas e fixe o `search_path`.
- Storage: buckets privados e policies em `storage.objects` (ex.: pasta com o id do usuário). URLs assinadas com validade curta.
- Edge functions: verificar o JWT do usuário e checar permissão dentro da função; CORS restrito.
- Auth: confirmação de e-mail ligada, URLs de redirect com lista exata, rate limits do Auth revisados, captcha (Turnstile/hCaptcha) ligado, MFA disponível.
- Rode o **Security Advisor** do painel do Supabase e o scan de segurança do Lovable antes de publicar, e corrija os avisos.
- Teste de verdade: com a chave `anon` e o token do usuário A, tente ler e alterar linhas do B pela API REST (veja `testes.md`).

## Firebase
- Security Rules de Firestore, Realtime Database e Storage: nunca deixar `allow read, write: if true` ou o modo teste que expira. Regras por dono: `request.auth.uid == resource.data.ownerId`.
- Validar formato e campos dentro das regras (o cliente escreve direto no banco).
- App Check ligado para dificultar uso da API fora do seu app.
- Chave do Admin SDK só no servidor/Cloud Functions.
- Testar as regras com o emulador e testes automatizados.

## Next.js
- Server Actions e Route Handlers são endpoints públicos: cada um confere sessão e permissão por conta própria.
- Não confie só no `middleware` para proteger rotas (já houve falha que permitia pular o middleware); confira a autorização também perto do dado.
- `NEXT_PUBLIC_*` vai para o navegador. Segredos só em variáveis sem esse prefixo e usados só no servidor (marque módulos com `import 'server-only'`).
- Cuidado ao passar objetos do servidor para Client Components: tudo que é passado vai para o navegador.
- Headers de segurança e CSP em `next.config` ou middleware.
- Mantenha o Next.js e o React atualizados: falhas críticas no framework já apareceram e são corrigidas em versões novas.

## React, Vite e SPAs em geral
- `VITE_*` e `REACT_APP_*` são públicos.
- Evite `dangerouslySetInnerHTML`; se precisar, DOMPurify.
- Token em cookie `HttpOnly` definido pelo back-end, não em `localStorage`.
- `vite build` sem source maps públicos.

## Django
- `python manage.py check --deploy` antes de cada deploy e corrigir os avisos.
- Produção: `DEBUG=False`, `SECRET_KEY` do ambiente, `ALLOWED_HOSTS` explícito, `SECURE_SSL_REDIRECT`, `SECURE_HSTS_SECONDS`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`, `CSRF_TRUSTED_ORIGINS`.
- Não usar `@csrf_exempt` sem motivo forte; não usar `|safe`/`mark_safe` com dado do usuário; `raw()`/`extra()` só com parâmetros.
- DRF: `DEFAULT_PERMISSION_CLASSES` = `IsAuthenticated` por padrão; `get_queryset` filtrando pelo dono; serializers com `fields` explícito (nunca `__all__` em escrita) e `read_only_fields` para dono, papel e status; throttling ligado.
- Admin em URL não óbvia, com MFA (`django-otp`) e só para staff.
- `django-csp` para CSP; `django-axes` ou `django-ratelimit` para login.

## FastAPI
- Autenticação como dependência global ou por router (`dependencies=[Depends(...)]`), não lembrando rota por rota.
- Modelos Pydantic separados para entrada e saída (`response_model`), para não devolver hash de senha ou campos internos nem aceitar `role`/`owner_id` do cliente.
- `/docs` e `/openapi.json` desligados ou protegidos em produção (`docs_url=None`).
- `CORSMiddleware` com lista de origens; `TrustedHostMiddleware`.
- Rate limit com `slowapi`; SQL via SQLAlchemy com parâmetros.

## Node.js / Express
- `helmet` para headers, `express-rate-limit`, `cors` com lista de origens, validação com Zod/Joi.
- Limite de tamanho do corpo (`express.json({ limit: '100kb' })`).
- Cuidado com prototype pollution ao mesclar objetos vindos do usuário.
- `NODE_ENV=production`; não devolver stack trace.

## Spring Boot
- Spring Security com `SecurityFilterChain` negando por padrão (`anyRequest().authenticated()`); `@PreAuthorize` nos métodos.
- Actuator: expor só `health` (e `info` se precisar); nunca `env`, `heapdump` ou `*` em produção.
- Bean Validation (`@Valid`), DTOs em vez de entidades na API, `BCryptPasswordEncoder` ou `Argon2PasswordEncoder`.
- CSRF ligado quando usar sessão.

## Hospedagens (Vercel, Netlify, Render, Railway, Fly)
- Variáveis de ambiente separadas por ambiente (preview não usa chaves de produção).
- Deploys de preview com proteção (senha ou login) se mostrarem dados reais.
- Domínios antigos e projetos parados removidos.
