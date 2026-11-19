---
name: seguranca-saas-dev
description: Segurança durante o desenvolvimento de qualquer SaaS, do primeiro commit ao lançamento. Cobre login, senha, MFA, OAuth, sessão/JWT, RBAC, multi-tenant, IDOR, Supabase/Firebase (RLS), APIs, upload, SSRF, rate limit, robôs, pagamentos, webhooks, IA, segredos, CI/CD, infra, domínio e e-mail, logs, backup, incidentes e LGPD. Use ao criar ou alterar login, rotas, banco, upload, integração, IA, pagamento ou deploy, e antes de lançar.
---

# Segurança no desenvolvimento de SaaS

Use esta skill enquanto CONSTRÓI um SaaS. Para auditar código já pronto, use `auditoria-seguranca-saas` (ou `security-audit`) e `auditoria-lgpd`, se estiverem instaladas.

## Arquivos de apoio (leia só o que a tarefa pede)
- `references/receitas.md`: como fazer cada tema certo (auth, autorização, entrada, upload, API, pagamentos, IA, infra, e-mail, incidentes...).
- `references/stacks.md`: armadilhas de cada stack (Supabase/Lovable, Firebase, Next.js, React/Vite, Django, FastAPI, Node/Express, Spring).
- `references/testes.md`: como testar a segurança (testes negativos, ferramentas grátis, roteiro de teste manual antes de lançar).

## Como adaptar ao projeto
- Antes de qualquer receita, leia o repo (e o `CLAUDE.md`, se houver) e descubra a stack (linguagem, framework, banco, hospedagem, BaaS), quem usa (pessoas ou empresas), que dados guarda e se há usuários no Brasil.
- Classifique os dados em público, pessoal ou sensível (financeiro, saúde, documentos, biometria, crianças). Quanto mais sensível, mais rígido o nível. Em dúvida, trate como sensível.
- O contexto do projeto (`CLAUDE.md` ou o pedido do usuário) vale mais que os exemplos daqui. Os exemplos de ferramenta são sugestões: use o equivalente da stack real.
- Por padrão o dono é fundador solo com orçamento curto: prefira o que é grátis e já vem no framework. Explique em português simples e curto o porquê de cada decisão de segurança.

## 7 princípios (valem para tudo)
1. **Superfície mínima.** Menos código, rota, porta e serviço exposto é menos coisa para atacar. Remova o que não é usado (rotas, contas, dependências, ambientes de teste esquecidos).
2. **Toda entrada é hostil.** Formulário, query string, header, arquivo, webhook, resposta de API de terceiro e texto lido pela IA: tudo é validado no servidor.
3. **Negar por padrão.** Todo endpoint exige autenticação e autorização, salvo os públicos de propósito (e esses ficam listados). Recurso novo nasce privado; tabela nova nasce com regra de acesso; bucket nunca é público.
4. **Menor privilégio.** Cada usuário, serviço, token e chave tem só a permissão necessária. Um componente invadido causa dano limitado.
5. **O servidor decide.** Preço, papel, dono do dado, limite de uso e status de pagamento são calculados ou conferidos no back-end. Esconder botão no front não protege nada.
6. **Criptografia que já existe.** Nunca invente criptografia, hash de senha, sessão ou token. Use bibliotecas e padrões consagrados do framework.
7. **Atualizar e observar.** Dependências monitoradas, análise estática no CI, logs de eventos importantes e alerta quando algo estranho acontece.

## Regras de trabalho
1. Antes de qualquer feature sensível (login, rota, tabela, upload, IA, pagamento, integração, deploy), responda em uma linha: **quem pode acessar, quais dados envolve, onde ficam os segredos e o que acontece se alguém abusar**.
2. Use o recurso do framework ou do provedor antes de escrever código próprio.
3. Nunca escreva segredo real no código, em exemplo, em teste, em log ou no front-end. Use variável de ambiente e `.env.example`; confirme que `.env` está no `.gitignore`.
4. Toda rota ou tabela nova ganha um **teste negativo**: usuário A tentando ler, editar ou apagar dado de B deve falhar (403/404). Veja `references/testes.md`.
5. Se instalar um pacote, confira que ele existe de verdade, é popular e é o oficial (IA às vezes inventa nomes de pacote, e golpistas publicam pacotes com esses nomes).
6. Se o usuário pedir algo inseguro (desligar RLS, CORS `*`, guardar senha em texto), explique o risco em uma frase e proponha o jeito seguro antes de fazer.
7. Ao terminar, rode a seção "Pronto quando" e diga ao usuário o que ficou pendente.

## Ordem sugerida (orçamento curto)
1. **Desde o primeiro commit (grátis):** hash de senha do framework, HTTPS, `.env` e `.gitignore`, secret scanning e push protection no GitHub, Dependabot, validação de entrada, autenticação em todo endpoint, RBAC + dono do dado (ou RLS no Supabase/Firebase), rate limit de login, 2FA nas contas do fundador (GitHub, hospedagem, domínio, e-mail, banco de dados, pagamento).
2. **Antes do primeiro cliente real:** WAF/CDN, captcha e verificação de e-mail no cadastro, ferramenta de erros, backup testado, headers de segurança, SAST e auditoria de dependências no CI, SPF/DKIM/DMARC, ambientes dev e produção separados, alerta de custo na nuvem, LGPD básica, MFA para admin, plano de incidente escrito, roteiro de `references/testes.md`.
3. **Antes de pagamento, IA com dados do usuário, dado sensível ou cliente empresa:** revisão completa com `security-audit` e `auditoria-lgpd`, MFA para usuários se o dado for sensível, log de auditoria, revisão jurídica quando o setor for regulado, e considerar um pentest feito por pessoa.

## Pronto quando (por feature)
- [ ] Rotas e tabelas novas exigem login e papel, e há teste negativo de acesso a dado de outro usuário ou tenant.
- [ ] Nenhum campo que o usuário não deveria mudar (papel, dono, preço, plano, status) é aceito do cliente.
- [ ] Entrada validada no servidor; SQL só parametrizado; saída escapada.
- [ ] Nenhum bucket, URL de arquivo ou tabela é público sem querer.
- [ ] `git grep` (ou `gitleaks`) não acha chave, senha ou token; nada secreto em variável que vai para o front.
- [ ] Login, cadastro, reset e endpoints caros devolvem 429 ao passar do limite.
- [ ] Erros não mostram stack trace, SQL ou caminho de arquivo ao usuário.
- [ ] Nenhum log contém senha, token, documento ou dado financeiro.
- [ ] Dependências e SAST sem falha alta aberta.
- [ ] Resumo ao usuário: o que foi protegido, o que ficou pendente e por quê.

## Pronto para lançar (uma vez, antes de abrir ao público)
- [ ] Modo debug desligado, docs da API (`/docs`, Swagger, actuator) fechadas ou protegidas.
- [ ] HTTPS com HSTS, headers de segurança, CORS com lista de origens.
- [ ] 2FA ligado em todas as contas do fundador; domínio com bloqueio de transferência.
- [ ] Backup automático e uma restauração testada.
- [ ] Alerta de custo e de erro configurados.
- [ ] Política de privacidade e termos publicados; usuário consegue exportar e excluir os dados.
- [ ] Plano de incidente escrito (quem faz o quê, como revogar chaves, como avisar usuários e ANPD).
- [ ] Roteiro manual de `references/testes.md` executado sem falha alta.
