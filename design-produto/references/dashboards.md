# Dashboards e telas iniciais

O dashboard tem um trabalho só: ajudar a pessoa a entender o que está acontecendo e decidir o que fazer em seguida. A maioria falha por tentar fazer coisas demais ao mesmo tempo. Em cerca de 1 a cada 5 produtos ele é a tela inicial, e por isso também vende o produto: um print dele deveria mostrar o que o produto faz, como a pessoa está e qual o próximo passo.

## Antes de desenhar

1. **Escolha o tipo.** Um dashboard tem um propósito principal:
   - **Operacional:** o que está acontecendo agora? (alertas, fila, contas vencendo)
   - **Estratégico:** estou no caminho certo? (metas, desempenho do mês)
   - **Analítico:** por que isso mudou? (exploração, filtros, comparações)

   Misturar alerta em tempo real com indicador de longo prazo e análise profunda na mesma tela é o que deixa um dashboard confuso. O que não é do tipo principal vai para outra aba ou página.

2. **Faça três perguntas:** que decisões a pessoa toma aqui? O que ela precisa ver primeiro? O que pode esperar ou ficar em outra visão?

3. **Faça uma coisa bem.** Se parece que precisa de um doutorado para usar, está complexo demais.

## Estrutura

- **Topo:** os poucos números que respondem "como estou?". Não é lugar para tudo que alguém pode querer um dia.
- **Meio:** tendências e o que mudou.
- **Embaixo:** detalhes para quem quer se aprofundar.
- **Topo da página:** a ação principal da tela (por exemplo, "Novo lançamento") e uma navegação simples, como um seletor de período.
- **Visão geral primeiro, detalhe sob demanda:** abas, filtros e páginas de detalhe em vez de um mega-dashboard. As pessoas querem a visão certa na hora certa.
- **Priorize no grid:** classifique cada bloco como alto, médio ou baixo. Os de prioridade alta vão em cima e à esquerda. O essencial (por exemplo, as tarefas do dia) não pode exigir um clique para ser visto.
- **Corte:**
  - busca duplicada
  - recurso que não faz sentido no domínio
  - card que ninguém sabe o que é
  - gráfico que repete o número ao lado
- **No celular,** um número protagonista com uma linha de contexto, e depois uma lista curta do que precisa de atenção, funciona melhor que uma grade de cards.

## Sidebar e navegação

- **A sidebar é a espinha dorsal:** guarda o que é global e fica sempre lá (navegação, conta, busca).
- **Cada link** tem ícone reconhecível e título curto. Isso facilita recolher a sidebar e adicionar um contador ou um chip "Novo".
- **Agrupe os links por relevância,** com um título pequeno para cada grupo. Configurações e ajuda ficam no fim.
- **O estado ativo** sempre aparece: fundo leve, uma barra lateral ou peso maior na fonte.
- **Muitos links:** aninhe em grupos que abrem e fecham. Para o que é raro (domínios, equipe, faturamento), use um popover na conta ou numa página de configurações com abas.
- **Troque o avatar com degradê e letra** por um cartão de conta (foto ou iniciais com cor chapada, nome e plano).
- **No celular:** barra de navegação embaixo com até 5 itens, ou um menu. O resto vai para "Mais".

## Componentes realistas

Cada card precisa fazer sentido no domínio e levar a uma ação.

- **Cartão de crédito:** mostra fatura, vencimento, pagamento mínimo e "Bloquear cartão". Não tem "Receber depósito".
- **Alerta:** valor, data, local e o que fazer. Por exemplo, um alerta de fraude com "Não fui eu".
- **Troque o dado genérico pelo útil.** "Vence dia 10, mínimo R$ 120" vale mais que "Taxa mensal".

## Tabelas e listas de dados

- **Categoria limitada** vira chip. **Número** fica alinhado à direita, com dígitos de largura fixa.
- **Texto longo** é truncado. **Linhas inativas** ficam mais claras.
- **Dado cronológico** vira linha do tempo, agrupada por dia. Pode ficar num painel lateral ou numa segunda coluna ao lado da tabela.
- **Avatar** para dizer quem fez e **ícone colorido** só quando a cor significa algo (vermelho = urgente).
- **Funções que tornam a tabela útil:** busca, filtro, ordenação, seleção múltipla com ações em lote e "copiar" no hover da célula.
- **Separar as linhas:** por espaço, linha fina ou fundo alternado. Uma lista empilhada sem borda em cada item fica mais limpa que um card por linha.

## Gráficos

**Escolha o gráfico pela pergunta.** Às vezes a melhor escolha é nenhum gráfico.

| Pergunta | Gráfico |
|---|---|
| Comparar categorias | barras (com ícone ou logo ao lado do nome) |
| Tendência no tempo | linha, ou sparkline quando é só a direção |
| Proporção de um todo | pizza ou rosca, só quando a proporção importa e são poucas fatias |
| Entrou x saiu | **barras de dois lados**: entrada sobe e saída desce, um par por período |
| Muitas variáveis | gráfico de bolhas (cor = tipo, tamanho = volume, posição = duas métricas) |
| Intensidade por horário ou dia | mapa de calor |
| Distribuição geográfica | mapa com regiões sombreadas e os números ao lado |

**Todo gráfico precisa de:**
- rótulos e números nos eixos
- grade discreta
- escala de tempo e um seletor de período
- um resumo em texto (o total ou a variação)

**Evite:**
- linha curva exagerada ou linha que some aos poucos
- formas inventadas
- gráfico sem rótulo
- gráfico e número dizendo a mesma coisa
- micro-gráficos onde antes havia botões ou ícones decorativos (essa troca é bem-vinda)

**Interação:** o hover mostra o valor (e a porcentagem) e escurece as outras barras. Um ícone abre o gráfico em tela cheia.

## Insights: dizer o que fazer

Os dashboards que as pessoas lembram não mostram só o que aconteceu. Eles colocam ao lado o que isso significa ou o que fazer. Exemplos:

- **Orçamento por dia:** "R$ 62 por dia até o dia 5" (valor livre dividido pelos dias que faltam).
- **Comparação com o mesmo ponto do período anterior:** "Gastos 18% menores que no mesmo dia do mês passado".
- **A parte que é da pessoa:** "3 contas vencem em 48h (R$ 410 da sua parte)".
- **Contexto no lugar de número solto:** "Seu melhor mês desde março".
- **Explicação feita por IA:** uma linha abaixo do gráfico explicando um pico, ou um campo para perguntar "por que isso mudou?". Dashboards com camada de IA são salvos como referência cerca de 2× mais.

## Histórias, métricas próprias e estados memoráveis

- **Antecipe:** resumo da semana, resumo do dia, destaques depois de uma ação (como o resumo depois de uma corrida). Isso dá sensação de conquista.
- **Formato "stories" no celular:** a pessoa passa pelos próprios dados como se fossem conteúdo, e isso é fácil de compartilhar.
- **Métrica própria:** um vocabulário que só o seu produto tem. Exemplos: a sequência de dias do Duolingo, a pontuação de prontidão do Oura, os anéis do Apple Watch. Quando a pessoa diz "fechei meus anéis", dificilmente troca de app.
  - Prefira progresso (anéis, porcentagem do mês em dia) a sequências que punem um deslize.
  - Não exponha dados de uma pessoa para as outras.
- **Fuja do molde com propósito:** visitantes como pontos num mapa ao vivo, um bolo de aniversário dentro do gráfico de participação, um mapa de calor de horários. A limpeza extrema também se destaca num mar de dashboards cheios.
- **Estado vazio que comemora:** o Mercury mostra um jogo quando você paga todas as contas, em vez de uma tabela vazia.
- **Teste final:** você tiraria print desta tela? Por quê? Os melhores dashboards não são os mais bonitos, mas os que sabem o que deixar de fora.

## Personalização (para B2B e produtos complexos)

- **Widgets** que a pessoa adiciona e remove, com um modo de edição e arrastar e soltar.
- **Visões diferentes** para tarefas diferentes, salvas como abas.
- Em app pessoal e simples, isso normalmente não vale a complexidade. Prefira uma tela padrão muito bem pensada.
