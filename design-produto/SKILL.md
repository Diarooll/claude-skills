---
name: design-produto
description: Design de interface completo para SaaS, dashboards, apps e landing pages, com regras práticas de hierarquia, layout, tipografia, cor, temas claro e escuro, componentes, estados, gráficos e onboarding, baseadas em designers de produto (Kole Jain, Mobbin, Eleken e outros). Use ao criar, redesenhar ou revisar qualquer tela, quando a interface estiver "poluída", "bagunçada" ou "com cara de feita por IA", ou ao montar um design system ou style guide.
---

# Design de produto

O objetivo é uma interface que a pessoa entende em segundos, usa sem instrução e que parece feita por um designer que conhece o negócio. Bonito vem depois de claro: os melhores produtos são os que sabem o que deixar de fora.

As regras estão resumidas aqui. Os detalhes, números e exemplos ficam em `references/`. Leia o arquivo da área antes de trabalhar nela:

| Arquivo | Quando ler |
|---|---|
| `references/fundamentos.md` | hierarquia, grid, espaçamento, tipografia, ícones, botões, sombras |
| `references/cor-e-tema.md` | paleta, cores com significado, modo escuro, contraste, tokens |
| `references/dashboards.md` | tela inicial de SaaS, tipos de dashboard, gráficos, insights, métricas próprias |
| `references/componentes-e-estados.md` | modal, popover, toast, listas, tabelas, formulários, estados, estados vazios, onboarding, movimento |
| `references/landing-pages.md` | página de venda, hero, seções de recursos |
| `references/auditoria.md` | revisar uma interface que já existe e montar o plano de correção |
| `references/fontes.md` | o que cada vídeo de referência ensina, com link |

## Como trabalhar

### 1. Entender antes de desenhar

Responda estas perguntas antes de abrir o CSS. Pergunte ao usuário o que não der para descobrir pelo código.

1. **Intenção:** o que a pessoa quer fazer nesta tela? Pode haver mais de uma intenção, como buscar algo específico ou só olhar.
2. **Decisão:** que decisão ela precisa tomar aqui?
3. **Primeiro olhar:** o que ela precisa ver primeiro para decidir?
4. **O que pode esperar:** o que pode ficar recolhido, numa aba ou em outra tela?
5. **Tipo de tela:** operacional (o que está acontecendo agora?), estratégica (estou no caminho certo?) ou analítica (por que mudou?). **Não misture os três numa tela só.**

A função vem antes da estética. Fonte, cor e ícone mudam a aparência, mas quase não mudam o que a tela faz. A funcionalidade só cresce quando a intenção do usuário cresce.

### 2. Montar a hierarquia

- **Regra dos 5 segundos:** em 5 segundos a pessoa entende a informação mais importante. Se não entender, a hierarquia está errada.
- **Ordem:** números principais em cima, o que mudou ou precisa de atenção no meio, detalhes embaixo.
- **Posição:** o mais importante fica em cima e à esquerda. Antes de montar o grid, classifique cada bloco como prioridade alta, média ou baixa.
- **Hierarquia é contraste:** o que importa é maior, mais pesado, com mais contraste ou colorido. O resto fica menor e mais apagado.
- **Um lugar para cada número.** O mesmo dado repetido em vários pontos da tela é sinal de interface sem dono.

### 3. Deixar o dado definir a forma

- Categoria fixa (status, tipo, departamento) vira **chip**.
- Número fica **alinhado à direita**, com `font-variant-numeric: tabular-nums`, para os dígitos alinharem.
- Dado no tempo vira **linha do tempo** ou **gráfico**, não tabela ordenada por data.
- "Quem fez" vira **avatar**: o olho reconhece mais rápido do que lê o nome.
- Texto longo é **truncado** com reticências e mostrado inteiro no tooltip.
- Item inativo fica **mais claro**.
- **A cor vem do dado:** vermelho porque é urgente, nunca porque fica bonito.

### 4. Mostrar menos e revelar quando precisar

- **Espectro de explicitação:** quanto mais importante a ação, mais visível ela é.
  - A ação principal está sempre à mostra.
  - A secundária aparece no hover, num menu "⋯" ou num popover.
  - A rara fica em configurações.
- Recurso novo nem sempre precisa de página nova. Muitas vezes é um popover, um drawer ou um estado escondido.
- **Explicação longa** vira tooltip, ícone de informação ou "Como funciona?" recolhível. Visível, no máximo uma frase.
- **Onboarding em sequência:** um passo por vez, dispensável e retomável. Nunca um modal com seis tópicos no primeiro login.

### 5. Desenhar a UI que não aparece

A maior parte do trabalho está no que não se vê na primeira olhada:

- **Estados de todo botão:** normal, hover, pressionado, desativado e carregando.
- **Estados de todo campo:** foco e erro.
- **Estados da tela:** vazia, carregando, com erro, com muitos dados.
- **Tooltips** em ícones e rótulos que podem confundir.
- **Aviso (toast)** depois de salvar.
- **Resposta otimista:** a interface reage na hora e desfaz se der erro.

Toda ação do usuário precisa de uma resposta visível.

### 6. Revisar

Antes de entregar, passe pelos sinais de "feito por IA" e pela checklist do fim deste arquivo. Abra a tela nos dois temas, no celular (360 a 390px) e no computador.

## Regras rápidas com números

- **Espaçamento:**
  - Use múltiplos de 4: 4, 8, 12, 16, 24, 32 e 48 px.
  - Dê mais espaço entre grupos do que dentro deles. É isso que separa as coisas, não caixas e bordas.
  - Referência: 32px entre seções, 16px dentro, 4 a 8px entre rótulo e valor.
- **Fontes:**
  - Uma família sans basta. Duas no máximo (uma de título e uma de texto), e só se tiver motivo.
  - Texto grande: espaço entre letras de −2% a −3% e altura de linha de 110% a 120%.
- **Tamanhos:**
  - Landing page aceita até uns 6 tamanhos de letra, com saltos grandes.
  - Dashboard e app pedem menos tamanhos e mais próximos. Dentro das seções, quase nada acima de 22 a 24px.
  - Exceção: o número principal de um app de celular pode ter 40 a 48px, com símbolo de moeda e centavos menores.
- **Ícones e botões:**
  - Ícone do tamanho da altura da linha do texto ao lado: 20px com texto de 14px e 24px com texto de 16px.
  - Uma biblioteca só (Lucide, Phosphor), nada de emoji.
  - Botão com largura de pelo menos 2× a altura. Alvo de toque com pelo menos 44px no celular.
- **Cor:**
  - Uma cor primária, rampa de claros e escuros dela, neutros e cores semânticas.
  - Proporção 60-30-10: 60% neutros, 30% cor de texto ou secundária, 10% destaque.
  - Contraste mínimo de 4,5:1 para texto e 3:1 para ícones, bordas de campo e texto grande.
- **Sombras:** sutis, com pouca opacidade e bastante blur. Card leva pouca sombra, o que flutua (popover, menu) leva mais. Se a sombra é a primeira coisa que se nota, está errada.
- **Modo escuro:**
  - O card fica mais claro que o fundo (não há sombra para separar).
  - A borda fica com pouco contraste e os chips menos saturados.
  - O fundo não precisa ser preto puro nem azul-marinho.
- **Movimento:**
  - Até uns 200ms dentro do app, e só quando explica o que aconteceu.
  - Nada de animação infinita em tela de trabalho.
  - Respeite `prefers-reduced-motion`.
- **Listas longas:** botão "Carregar mais" em vez de rolagem infinita, que tira o controle e esconde o rodapé.

## Sinais de "feito por IA" (procure e corrija)

1. Emojis no lugar de ícones.
2. Cores escolhidas pela IA: muito vivas, sem relação entre si, degradê roxo-azul, brilho neon.
3. Os mesmos indicadores (KPIs) repetidos em vários lugares da mesma tela ou do mesmo app.
4. Avatar redondo com degradê e uma letra no meio.
5. Cards que não fazem nada: não levam a uma ação nem respondem uma pergunta.
6. Cards com botões demais visíveis. As ações secundárias deveriam estar num menu "⋯".
7. Fileira de 4 cards de indicador igualzinha no topo de toda página.
8. Gráficos sem rótulo, sem grade e sem escala, ou com formas estranhas que ninguém sabe ler.
9. Gráfico e número dizendo a mesma coisa lado a lado.
10. Componentes que não fazem sentido no domínio, como um cartão de crédito com botão "receber depósito".
11. Tudo dentro de caixa com borda arredondada e sombra, inclusive cada linha de uma lista.
12. Parágrafos explicando regras no meio da tela.
13. Landing page na fórmula: hero centralizado, 3 cards iguais com ícone e CTA no fim, sem nenhuma imagem do produto.
14. Nenhum tooltip, nenhum estado vazio pensado e nenhum estado de carregamento ou erro.

## O que torna uma tela memorável

Uma tela clara já é melhor do que a maioria. Para ir além (ver `references/dashboards.md`):

- **Insight ao lado do número:** não só o que aconteceu, mas o que fazer. Exemplo: "R$ 62 por dia até o dia 5".
- **Histórias com o dado:** resumo da semana e destaques que dão sensação de conquista.
- **Métrica própria do produto:** como a sequência de dias do Duolingo ou os anéis do Apple Watch. Sem punir quem perde a sequência.
- **Estado vazio que comemora ou convida**, em vez de "Nada aqui". Exemplo: o Mercury comemora quando todas as contas estão pagas.
- **Pergunte:** "eu tiraria print desta tela para mostrar para alguém?"

## Regras de conduta

- **Pergunte antes de decidir direção visual** (paleta, fontes, estilo) quando o usuário não definiu. Mostre 2 ou 3 opções aplicadas a uma tela real e marque uma como recomendada.
- **Copie a lógica das referências, não o layout.** Use apps reais (Mobbin, apps conhecidos do mesmo setor) em vez de vitrines com designs que não funcionam.
- **Respeite os padrões que as pessoas já conhecem:**
  - Leitura de cima para baixo e da esquerda para a direita.
  - Navegação no topo ou na lateral.
  - Configurações e ajuda no fim do menu.
  - Diferencie nos detalhes, não quebrando o básico.
- **Design system é uma linguagem comum, não uma prisão.** Siga os tokens do projeto. Quebre a regra só com intenção, e explique por quê.
- **Não remova funcionalidade para limpar a tela.** Mova para o lugar certo ou recolha.
- **Em projeto que já existe**, leia os tokens e componentes atuais antes de propor. Trabalhe em etapas e mostre o plano antes de mudar muita coisa.

## Checklist antes de entregar

- [ ] Dá para entender o principal da tela em 5 segundos.
- [ ] Cada tela tem uma ação principal clara. As outras são secundárias ou ficam escondidas.
- [ ] Cada número importante aparece num lugar de destaque só.
- [ ] Espaçamentos da escala de 4, com mais espaço entre grupos do que dentro.
- [ ] No máximo 5 ou 6 tamanhos de letra, e só os tokens do projeto.
- [ ] Cor sempre com significado, e o mesmo significado no app inteiro.
- [ ] Contraste conferido nos dois temas: texto 4,5:1 e componentes 3:1.
- [ ] Ícones da mesma biblioteca e do tamanho certo. Nenhum emoji.
- [ ] Listas com divisória ou espaço, não um card por item. Números alinhados à direita.
- [ ] Estados de botão, campo, vazio, carregando e erro feitos.
- [ ] Tooltip em todo botão só com ícone e `aria-label` junto.
- [ ] Nada dos 14 sinais de "feito por IA".
- [ ] Testado no celular e no computador, com movimento reduzido respeitado.
