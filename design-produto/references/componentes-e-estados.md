# Componentes, estados e movimento

## Os 4 componentes que montam quase qualquer tela

1. **Listas e tabelas:** os componentes mais comuns, inclusive a sidebar.
   - Separe as linhas por **espaço**, **linha fina** ou **cor**.
   - Uma tabela vira ferramenta quando tem busca, filtro e ordenação.
2. **Cards:** gráficos, avisos e resumos. Deixe as margens folgadas, para o conteúdo não ficar apertado.
3. **Campos (inputs):** formulários e configurações.
4. **Abas:** visões novas do mesmo assunto sem lotar a sidebar (por exemplo, "Uso" e "Faturamento" numa página só).

Domine esses quatro e você monta qualquer página.

## Popover, modal, página ou toast

| Use | Quando | Comportamento |
|---|---|---|
| **Popover** | opções simples (exibição, filtros, compartilhar, links raros da conta) | não bloqueia; fecha ao clicar fora |
| **Modal** | criar ou editar algo ligado à tela atual (novo item, formulário médio) | bloqueia; precisa de salvar ou cancelar |
| **Drawer ou painel lateral** | detalhe de um item sem sair da lista (linha do tempo, histórico) | a lista continua visível |
| **Página nova** | conteúdo grande ou permanente (o detalhe completo de um item) | sempre com voltar ou breadcrumb |
| **Toast** | confirmar uma ação, avisar, mostrar um erro sem tomar a tela | some sozinho; pode ter "Desfazer" |

- **Depois de um modal,** confirme com um toast ("Link criado"), porque a pessoa não viu a mudança acontecer.
- **Formulário curto num painel lateral grande** fica vazio. Formulário médio vai num modal, com as opções avançadas recolhidas por padrão.

## Divulgação progressiva

Hierarquia também é o que você mostra e o que você esconde.

- **Espectro de explicitação** (da mais visível para a menos):
  1. botão global sempre visível, com texto
  2. botão com ícone e texto
  3. só ícone
  4. ícone que aparece no hover
  5. item de menu "⋯"
  6. configurações

  Quanto mais importante e frequente a ação, mais alto ela fica.
- **Ação secundária na linha** (remover, editar, contestar): aparece no hover, com tooltip, no computador. No celular, vai para o menu "⋯", deslizar a linha ou toque longo, como no app Lembretes do iPhone.
- **Dentro de um popover,** a ação principal vem primeiro. Por exemplo, a busca no topo do "Compartilhar".
- **Cards com muitos botões:** junte os botões num menu "⋯", troque chips com texto por ícones e deixe só a ação principal à mostra.
- **Busca e menus** podem encolher e se expandir ao tocar, quando o espaço é pouco.

## A UI que não se vê

Uma tabela que parece pronta precisa de tudo isto, que não aparece na primeira olhada:
- chip de "copiar" no hover das células
- indicador de comentário
- menu de linha
- seleção múltipla
- estados vazios, de carregamento e de erro
- tooltips
- drawers e modais com seus próprios estados

**Antes de considerar uma tela pronta, liste esses estados.**

## Estados e resposta

Toda ação precisa de uma resposta visível.

- **Botão** (no mínimo): normal, hover, pressionado (`scale(.97)` ou escurecer) e desativado. Mais o estado carregando (spinner) quando a ação demora.
- **Botão desativado** quase sempre é pior que um botão ativo que explica o problema quando clicado. Evite quando der.
- **Campo:**
  - foco visível (anel de 2px na cor de destaque)
  - erro com borda vermelha e mensagem curta embaixo dizendo o que fazer
  - aviso para problema opcional
  - placeholder com exemplo real, não repetindo o rótulo
- **Foco de teclado** visível em tudo que é clicável (`:focus-visible`).
- **Carregamento:**
  - Use esqueleto (blocos cinza no formato do conteúdo) para listas e cards, e spinner para botões.
  - Para ações rápidas, o melhor é não mostrar carregamento nenhum (veja a resposta otimista abaixo).
- **Resposta otimista:** ao concluir, excluir ou marcar como pago, a interface muda na hora, como se o servidor já tivesse confirmado. Se der erro, volta como estava e mostra um toast. É isso que faz o app parecer rápido (o Gmail some o e-mail na hora).
- **Sucesso:** toast curto, sem "com sucesso!". Exemplo: "Gasto de R$ 45 registrado".
- **Erro:** diga o que aconteceu e o que fazer. Exemplo: "Não deu para salvar. Confira sua internet e tente de novo."

## Tooltips e ajuda contextual

- **Quase todo dashboard de iniciante esquece os tooltips.** Não suponha que a pessoa entende seus ícones ou rótulos.
- **Tooltip e `aria-label`** em todo botão só com ícone.
- **Ícone de informação** ao lado de métricas que podem gerar dúvida ("Livre para gastar", "Sua parte"), com uma ou duas frases.
- **Explicação longa** vai num "Como funciona?" recolhível, nunca num parágrafo fixo no meio da tela.
- **Ajuda dentro do app** (em produtos maiores): um ponto fixo e fácil de achar com base de conhecimento, contato com o atendimento, "sugerir recurso" e página de status.

## Estados vazios

O estado vazio é um convite, não um pedido de desculpas. A estrutura é: título curto, uma frase e um botão com verbo.

- **Primeira vez (nada cadastrado):** explique o valor e dê atalhos. Exemplo: "Seu saldo ainda não desconta contas fixas", com os chips "Aluguel", "Luz", "Internet" e "Condomínio", que abrem o formulário já preenchido.
- **Tudo feito (zerou a lista):** comemore. Exemplo: "Tudo pago este mês", com um check e, no máximo, uma micro-animação curta.
- **Filtro sem resultado:** diga que é o filtro e ofereça "Limpar filtros".
- **Erro de carregamento:** o que aconteceu e o botão "Tentar de novo".
- **Evite:** "Nada aqui", "Nenhum dado encontrado" sem saída, ou tabela vazia só com o cabeçalho.

## Onboarding

- **Sequência, não aula.** Comece com um tooltip apontando a ação mais importante. Quando a pessoa fizer, aparece o próximo, ou uma checklist pequena no canto.
- **Checklist de primeiros passos:** leva a ações reais, mostra o progresso ("2 de 5") e destaca só o próximo passo.
- **Sempre opcional:** minimizar, dispensar e retomar depois pelo menu. Nem todo mundo precisa da mesma curva de aprendizado.
- **Nunca** um modal com seis tópicos explicando o produto inteiro no primeiro login. A pessoa esquece tudo assim que fecha.

## Formulários

- **Mostre o mínimo para concluir.** O resto fica em "Mais detalhes" ou "Opções avançadas", recolhido por padrão, mas aberto se a pessoa já usou aqueles campos.
- **Campo que depende de outro** só aparece depois da escolha. Exemplo: "Quem pagou" só aparece depois de escolher a casa.
- **O primeiro campo importante** recebe foco automático. No celular, o teclado certo (`inputmode="decimal"` para valor).
- **Opções frequentes** viram chips em vez de select. O select fica para listas longas.
- **Valide ao sair do campo,** não a cada tecla. Mensagem de erro do lado do campo.

## Microinterações

- **Feedback a mais, sutil e ligado à tarefa:**
  - chip "Copiado" que sobe ao copiar
  - hover no gráfico mostrando valor e porcentagem
  - check que se desenha ao concluir
- **Em dashboard e app, o movimento é contido e focado no usuário.** Gráficos são o lugar onde dá para ser um pouco mais criativo.

## Movimento

- **A animação precisa trazer clareza ou função:** um menu que abre porque não cabia, uma busca que expande ao tocar, um item que vai para a lista nova. Animação que não faz nada (portfólio cheio de efeito) atrapalha.
- **Botões** quase sempre têm uma pequena animação de hover ou pressionado.
- **Scrolljacking** (quando a página controla a rolagem): raramente ou nunca.
- **Duração dentro do app:** 150 a 250ms. Entradas de página e de landing podem chegar a uns 600ms.
- **Curvas:**
  - entrada: ease-out
  - saída: ease-in e mais rápida
  - coisas que mudam de tamanho e lugar: ease-in-out
- **Nada de animação infinita** (brilho correndo, bolha se mexendo) em tela de trabalho.
- **`prefers-reduced-motion`:** desligue as animações não essenciais.
- **Landing pages** podem usar mais movimento: scroll que revela etapas, mockups animados do produto. Use CSS (o mais leve) e, para efeitos ricos, Rive, Lottie ou Framer Motion.
