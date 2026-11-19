# Regras por stack

Aplique a seção de cada stack detectada. As correções do relatório devem usar os recursos da stack daqui.

## FastAPI
- **Detectar:** `fastapi` nas dependências; `FastAPI()`, `APIRouter`.
- **Auth:** rotas sem `Depends(get_current_user)` (ou `dependencies=[...]` no router/app). Confira se `get_current_user` valida o JWT (algoritmo fixo, `exp`) e se rotas de admin têm dependência de papel.
- **IDOR:** `db.get(Model, id)` / `select(Model).where(Model.id == id)` sem `Model.owner_id == user.id`.
- **Mass assignment:** o mesmo schema Pydantic para entrada e saída, ou `Model(**payload.dict())` com campos sensíveis; falta de `response_model` (vaza hash de senha e campos internos).
- **Injeção:** `text(f"...")`, `execute(f"...")`.
- **Config:** `docs_url`/`openapi_url` ativos em produção; `CORSMiddleware(allow_origins=["*"], allow_credentials=True)`; sem rate limit (`slowapi`).
- **Correção típica:** `def get_owned(id, user=Depends(get_current_user))` que filtra pelo dono e devolve 404; schemas `XCreate`/`XUpdate`/`XOut` separados.

## Django / Django REST Framework
- **Detectar:** `django` nas dependências; `manage.py`, `settings.py`.
- **Rodar (somente leitura):** `python manage.py check --deploy` com settings de produção, se possível.
- **Config:** `DEBUG`, `SECRET_KEY` no código, `ALLOWED_HOSTS`, `SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`, `SECURE_HSTS_SECONDS`, `CORS_ALLOW_ALL_ORIGINS`.
- **Auth:** views sem `@login_required`/`LoginRequiredMixin`; DRF sem `DEFAULT_PERMISSION_CLASSES` ou com `AllowAny`; `permission_classes` vazios.
- **IDOR:** `Model.objects.get(pk=pk)` ou `get_object_or_404(Model, pk=pk)` sem `owner=request.user`; `ViewSet.queryset = Model.objects.all()` sem `get_queryset` filtrando.
- **Mass assignment:** `fields = '__all__'` em serializer/ModelForm de escrita; falta de `read_only_fields` para dono, papel, status.
- **Injeção/XSS/CSRF:** `.raw()`/`.extra()`/`cursor.execute` com f-string; `|safe`, `mark_safe`, `autoescape off`; `@csrf_exempt`.
- **Correção típica:** `get_queryset(self): return Model.objects.filter(owner=self.request.user)`; `perform_create(self, s): s.save(owner=self.request.user)`.

## Spring Boot
- **Detectar:** `spring-boot` em `pom.xml`/`build.gradle`.
- **Auth:** `SecurityFilterChain` com `permitAll()` amplo, `anyRequest().permitAll()`, `csrf().disable()` com sessão; métodos sem `@PreAuthorize` onde o projeto usa; `@EnableMethodSecurity` ausente.
- **IDOR:** `repository.findById(id)` sem checar `getOwner().getId()` contra o usuário autenticado; prefira `findByIdAndOwnerId`.
- **Mass assignment:** `@RequestBody` recebendo a própria `@Entity`; use DTO.
- **Injeção:** `createNativeQuery`/`@Query(nativeQuery = true)` ou `JdbcTemplate` com concatenação.
- **Config:** Actuator expondo `env`, `heapdump`, `*`; `spring.jpa.show-sql` em produção com dados; senhas em `application.properties` versionado; `server.error.include-stacktrace=always`.
- **Correção típica:** `@PreAuthorize("@guard.isOwner(#id, authentication)")` ou consulta por dono; DTO com Bean Validation.

## Node.js / Express / NestJS
- **Detectar:** `express`, `@nestjs/core`, `fastify` no `package.json`.
- Falta de `helmet`, `express-rate-limit`, `cors` com origem; `req.body` salvo direto (`Model.create(req.body)`); `JSON.parse`/merge de objetos do usuário (prototype pollution); `child_process.exec` com entrada; Guards ausentes no NestJS.

## React / Vite / SPA
- Segredos em `VITE_*`/`REACT_APP_*` ou hardcoded; chamadas com chave secreta a OpenAI/pagamento direto do navegador.
- `dangerouslySetInnerHTML` sem DOMPurify; token em `localStorage`; rotas "protegidas" só no front (confirme a proteção na API).
- Source maps em produção (`build.sourcemap`).

## Next.js
- Server Actions e Route Handlers sem checagem de sessão e permissão dentro deles; proteção feita só no `middleware`.
- Segredos em `NEXT_PUBLIC_*`; módulos de servidor importados em Client Components (falta `server-only`); objetos completos do banco passados como props para o cliente.
- Versão do Next/React com vulnerabilidade conhecida (`npm audit`).

## Supabase
- **Detectar:** `@supabase/supabase-js`, pasta `supabase/`, URLs `*.supabase.co`.
- Migrações/SQL: tabelas sem `enable row level security`; policies `using (true)` ou só para `select`; `update` sem `with check`; permissão baseada em `user_metadata`; views sem `security_invoker`; funções `security definer` sem checar `auth.uid()` e sem `search_path`.
- `service_role`/chave secreta no front ou no repositório.
- Storage: buckets públicos com dados de usuário; policies em `storage.objects`.
- Edge functions sem verificar o JWT.
- Se as policies estiverem só no painel (sem migrações no repo), marque como "não verificável" e peça ao usuário para rodar o Security Advisor do Supabase.

## Firebase
- `firestore.rules`/`storage.rules`/`database.rules.json` com `if true`, regras de modo teste com data, ou sem checar `request.auth.uid`.
- Admin SDK ou credenciais de service account no front/repo; App Check ausente.

## PostgreSQL (qualquer back-end)
- Usuário da aplicação como superuser ou dono de tudo; string de conexão no código; `sslmode` desligado para banco remoto.
- Tabelas sensíveis sem filtro obrigatório por dono na camada de dados (repositório/manager) e sem RLS como segunda camada.
