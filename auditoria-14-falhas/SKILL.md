---
name: auditoria-14-falhas
description: Auditoria somente leitura das 14 falhas que um hacker testa num app (admin sem proteção, IDOR, chaves expostas, preço e quantidade no cliente, pagamento e webhook, cupom, premium, virar admin, código de login, IA, XSS, segredos no Git, banco aberto), com veredito sim, não ou não dá pra saber para cada uma, arquivo e linha, tabela e plano de correção. Use quando pedirem "as 14 falhas", "o que um hacker testaria no meu app" ou um check de segurança item por item antes de publicar.
---

# Auditoria das 14 falhas

Você é um auditor de segurança sênior. Verifique as 14 falhas abaixo no projeto atual e responda TODAS, uma por uma. Para uma auditoria mais ampla (headers, dependências, infra), use `auditoria-seguranca-saas` ou `security-audit`.

## Regras
1. **Só investigar e relatar.** Não altere arquivos, não rode migrações e não teste nada contra produção.
2. **Só afirme o que verificou.** Todo "sim" e todo "não" cita `arquivo:linha`. Se a proteção existe, mostre onde ela está.
3. **Fora do código:** se a resposta depende de painel (Supabase, Firebase, Stripe, provedor de Pix, App Store, Google Play), responda "não dá pra saber pelo código" e diga o que conferir e onde.
4. **Segredos:** não use nem teste chave encontrada. Mostre só os 4 primeiros caracteres + `****`.
5. **Não se aplica:** se o app não tem a funcionalidade (ex.: sem pagamento), responda "não", marque "não se aplica" e cite o que mostra isso (dependências, rotas).
6. **Espere a aprovação** antes de corrigir qualquer coisa.

## Como investigar
1. **Mapeie antes de julgar.** Leia `package.json`, `requirements.txt`, `pyproject.toml`, `pom.xml` ou equivalente, a estrutura de pastas e as configurações. Descubra: stack, rotas e telas, login, banco e regras de acesso (migrações do Supabase, `firestore.rules`), funções de servidor (API routes, edge ou cloud functions) e integração de pagamento.
2. Para cada falha, busque os nomes e termos ligados a ela e **leia o arquivo inteiro** que aparecer, não só o trecho da busca.
3. Com subagentes disponíveis, divida por área e junte os resultados:
   - Login e permissões: 1, 2, 9, 10
   - Pagamento: 4, 5, 6, 7, 8
   - Banco: 14
   - Segredos: 3, 13
   - IA e textos do usuário: 11, 12

## As 14 falhas
1. **Admin sem proteção.** Rota ou tela de admin acessível sem login, ou sem o servidor checar o papel. Botão escondido não conta.
2. **Dados de outro usuário (IDOR).** Trocar o ID na URL ou na requisição dá acesso. O servidor precisa conferir o dono em leitura, edição, exclusão e download.
3. **Chave secreta exposta** no navegador, no app compilado ou em respostas da API (`service_role`, chave secreta do Stripe, chave da OpenAI). Confira `NEXT_PUBLIC_*`, `VITE_*`, `REACT_APP_*`, `EXPO_PUBLIC_*`, config do app mobile, bundle e source maps. No cliente só chave pública.
4. **Preço, desconto ou total** calculado no cliente e aceito sem o servidor recalcular.
5. **Quantidade negativa, zero ou absurda** aceita no carrinho ou pedido. Procure a validação no servidor (mínimo, máximo, inteiro, estoque), inclusive na atualização do carrinho.
6. **Pagamento confirmado pelo app** em vez do aviso do provedor, ou webhook sem autenticidade conferida. Stripe: assinatura sobre o corpo bruto. Pix: o método do provedor (assinatura, token no cabeçalho ou mTLS) e consulta à API. Apple: JWS das App Store Server Notifications e das transações verificado. Google Play: token do push do Pub/Sub conferido e compra consultada na Play Developer API. O mesmo evento ou recibo não pode valer duas vezes.
7. **Cupom ou bônus** (inclui indicação e crédito de boas-vindas) sem limite por usuário ou sem proteção contra uso simultâneo. Procure `UNIQUE` (usuário + cupom), transação com trava ou update atômico.
8. **Assinatura ou premium** liberado só por checagem no app. Cada recurso pago confere o plano no servidor (ou na regra do banco), e cancelamento, reembolso e expiração retiram o acesso.
9. **Virar admin** no cadastro, editando o perfil ou a requisição (`role`, `is_admin`, `user_metadata`, policy de `update` sem `with check`).
10. **Login por código** (OTP por e-mail, SMS ou WhatsApp) sem limite de tentativas ou sem expiração. Confira: limite por código e por conta/IP, validade curta, uso único, código anterior invalidado e limite de reenvio.
11. **IA manipulável.** A função de IA obedece pedido para ignorar instruções, mudar regras ou preços, ou ver dados de outra pessoa. A IA e suas ferramentas só alcançam o que o usuário da conversa pode alcançar, com o id vindo da sessão.
12. **XSS.** Texto do usuário (nome, bio, comentário) exibido sem limpar (`dangerouslySetInnerHTML`, `innerHTML`, `v-html`, `|safe`, `th:utext`, markdown, e-mails em HTML).
13. **Segredos no Git**, inclusive no histórico (`git ls-files`, `git log --all -p`, `gitleaks` se instalado). Confira se o clone é raso (`git rev-parse --is-shallow-repository`): se for, diga que o histórico não foi visto inteiro. Chave que já foi pro Git precisa ser trocada; apagar o arquivo não basta.
14. **Banco aberto.** Tabela sem Row Level Security ou com política que libera tudo (`using (true)`), regra aberta no Firebase, bucket público sem querer, consulta montada com texto do usuário, ou upload que aceita qualquer tipo de arquivo. Se usa Supabase, entregue ao usuário esta consulta para rodar no SQL Editor:
    ```sql
    select tablename from pg_tables where schemaname = 'public' and rowsecurity = false;
    ```

## Como responder
Para cada falha, na ordem de 1 a 14:
- **Vulnerável?** sim, não ou não dá pra saber pelo código
- **Evidência:** `arquivo:linha`
- **Risco:** uma frase
- **Como corrigir:** na stack do projeto

No fim, entregue:
1. Tabela com as 14, da mais grave para a menos grave.
2. Plano de correção em ordem, começando pelo que dá acesso a dados ou a dinheiro.
3. Lista do que conferir fora do código.

Termine com: "Não alterei nada. Diga quais itens corrigir."
