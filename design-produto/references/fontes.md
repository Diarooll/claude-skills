# Fontes

Resumos dos 10 vídeos usados nesta skill. Cada resumo foi pedido ao Gemini do próprio YouTube (botão "Perguntar") e conferido com a transcrição do vídeo. Os números entre parênteses são o ID do vídeo: `https://www.youtube.com/watch?v=ID`.

| # | Vídeo | Canal |
|---|---|---|
| 01 | 5 SaaS UI/UX mistakes that SCREAM you Vibe Code | Kole Jain |
| 02 | The 3 dashboard UI flaws that give away you've NEVER built one | Kole Jain |
| 03 | I Studied 2,108 Dashboards To See What Sticks | Mobbin |
| 04 | SaaS Dashboard Redesign: A Practical UX Guide | Eleken |
| 05 | Redesigning a Finance Dashboard UI from SCRATCH | Kole Jain |
| 06 | EVERYTHING you need to know to build a Dashboard UI in 8 minutes | Kole Jain |
| 07 | Every UI/UX Concept Explained in Under 10 Minutes | Kole Jain |
| 08 | 5 Dashboard Must-Haves: Exceptional SaaS Design | UserActive |
| 09 | Go from VIBE DESIGNS to PRO DESIGN - 2 TIPS | DesignCourse |
| 10 | How to think like a GENIUS UI/UX designer | Kole Jain |

## 01 Kole Jain - 5 SaaS UI/UX mistakes that SCREAM you Vibe Code (PDcQJOPby1k)
1. Visual e dashboards: fuja de emojis, use Phosphor/Lucide. Não aceite cores da IA (brilhantes, sem harmonia), paleta sóbria. Troque botões/ícones repetidos por micro-gráficos nos KPIs.
2. Layout e hierarquia: tire informação redundante da sidebar, o que não é navegação primária vai para Dashboard/Analytics. Troque círculo de gradiente com letra por account card. Formulário com espaço: modal com opções avançadas recolhidas.
3. Billing/usage: elimine cards inativos, use abas. Preço: nome do plano menor, valor mensal maior, mostre desconto e diferença entre planos. Evite 5 planos.
4. Analytics: features simples de alto valor (toggle para comparar). Gráfico certo para o dado (mapa com regiões + dados ao lado em vez de barras genéricas).
5. Landing: apresentação gera confiança e conversão; use gráficos reais (screenshots do app, cards inclinados) em vez de ícones genéricos.
Extra (transcrição): KPIs repetidos 3x num app pequeno; card com botões demais -> menu de 3 pontos, chips viram ícones; card que não faz nada sai.

## 02 Kole Jain - The 3 dashboard UI flaws that give away you've NEVER built one (Ksx9C2-3yMo)
1. Dados guiam a UI: chips para categorias limitadas; números alinhados à direita (dígitos por casa decimal); truncar texto longo; linhas inativas mais claras; dado cronológico vira linha do tempo, não tabela; cor vem do dado (vermelho = urgente); avatar para associar "quem" rápido; gráfico para resumir dados com dimensão de tempo.
2. Divulgação progressiva: ações pouco usadas em popover; espectro de explicitação (importância = visibilidade): primária sempre visível, secundária no hover com tooltip; onboarding em sequência (tooltip/checklist), nunca um modal de 6 tópicos no login.
3. UI que não se vê: chips de copiar, indicadores de comentário, estados de hover, vazio, drawers e modais; tooltips em ícones e rótulos ambíguos (quase sempre esquecidos). Nova feature nem sempre precisa de página nova.

## 03 Mobbin - I Studied 2,108 Dashboards To See What Sticks (kdRkuqu8apE)
1. Sinais: dashboards polidos mas esquecíveis; os melhores colocam o insight ao lado do gráfico (o que aconteceu + o que fazer).
2. Antecipação: contar uma história com o dado: resumo semanal, resumo diário, estatísticas viram destaques que dão sensação de conquista.
3. Quebrar o molde: tempo real (Shopify Live View), limpeza visual se destaca (Visitors), heat map para horários de pico (Front), toque lúdico no gráfico (Cake), estado vazio gamificado após pagar contas (Mercury).
4. O pitch: o dashboard é a tela inicial em ~1 de cada 5 produtos; um screenshot deve mostrar o que o produto faz, como estou e o próximo passo. Mobile: dados em formato "stories" (Opal) são naturais e compartilháveis.
5. Métricas próprias: streak (Duolingo), readiness score (Oura), fechar os anéis (Apple) aumentam fidelidade.
6. Futuro: IA explica o "por quê" (prompt abaixo do gráfico ou camada de conversa); dashboards com IA têm ~2x mais saves. Lição final: os melhores sabem o que omitir.

## 04 Eleken - SaaS Dashboard Redesign: A Practical UX Guide (KEyLUlIkQHw)
- Tipo de dashboard: operacional (o que está acontecendo agora?), estratégico (estamos no caminho?), analítico (por que mudou?). Não misture os três numa tela.
- Regra dos 5 segundos: o mais importante entendido em 5s. Topo: números-chave; meio: tendências; base: detalhes.
- Cortar desordem: separar em abas/visões; tela padrão limpa, detalhes sob demanda. "Usuários não querem um mega-dashboard, querem a visão certa na hora certa."
- Gráfico certo: barras comparam categorias; linhas mostram tendência no tempo; pizza só quando proporção importa; às vezes nenhum gráfico. Sparklines para tendência leve. Visão geral primeiro, detalhe sob demanda.
- Cor com propósito: verde bom, vermelho problema, amarelo atenção; significado nunca muda entre seções.
- Ajuda contextual: tooltips, ícones de info, explicação inline curta. Reduz tickets de suporte.
- Redesign começa com 3 perguntas: que decisões o usuário toma? o que ele precisa ver primeiro? o que pode esperar em outra visão? Copie a lógica e a hierarquia das referências, não o layout.

## 05 Kole Jain - Redesigning a Finance Dashboard UI from SCRATCH (Yr2uIcFZDDQ)
1. Hierarquia e navegação: corte redundância (duas buscas, recursos sem sentido no contexto); sidebar para navegação e coisas globais (logo, menu, equipe, configurações embaixo); o essencial (ex.: tarefas) não pode exigir clique extra para ser visto.
2. Componentes realistas: cada card reflete o uso real (cartão de crédito tem "bloquear cartão", não "receber depósito"); dado útil no lugar de genérico (vencimento e pagamento mínimo em vez de "taxa mensal"); logo com opacidade baixa como textura.
3. Grid e prioridade: o mais importante em cima e à esquerda; ranquear cards por prioridade (alta/média/baixa) antes de montar o grid; gráfico sem rótulo não significa nada; se gráfico e número dizem a mesma coisa, fique com um só.
4. Alertas e atividade: troque navegação confusa (bolinhas minúsculas) por componentes acionáveis (alerta de fraude com valor, data e local); diagramas bonitos sem contexto viram informação acionável.
5. Dados: entrada e saída de dinheiro = barras de dois lados (sobe receita, desce despesa); escolha do gráfico decide a usabilidade; preencha lacunas com o que falta de verdade no domínio (ex.: linha de crédito). Linhas curvas exageradas e linhas que somem = ruim; adicione grade e seletor de período.

## 06 Kole Jain - EVERYTHING you need to know to build a Dashboard UI in 8 minutes (B7k5rOgmOGY)
1. Sidebar = espinha dorsal com o que é global e persistente. Ícone reconhecível + título curto (facilita colapsar e pôr badge). Agrupe por relevância; configurações e ajuda embaixo; estado ativo sempre visível. Muitos links: aninhar em dropdown.
2. Layout: o dashboard faz poucas coisas muito bem ("se parece que precisa de PhD, está complexo demais"). Dashboard usa letra menor e menos salto entre tamanhos que landing page; grid seguido à risca. O conteúdo principal reflete a prioridade do usuário (ex.: finanças = investimentos/saldo no topo). Topo da página = ação principal e navegação simples. Lista empilhada com menos bordas = menos ruído; pense no estado vazio. Seleção múltipla revela ações em lote.
3. Gráficos: nada de formas estranhas; linha básica com grade e números, resumo e seletor de período; barras com ícone/favicon ao lado para identificar.
4. Popover (simples, não bloqueia, fecha ao clicar fora) x modal (complexo, bloqueia, salvar/cancelar, ligado à tela atual) x página nova (conteúdo grande/permanente, com voltar ou breadcrumb). Toast confirma ações e mostra avisos e erros sem tomar a tela.
5. 4 componentes que montam qualquer tela: listas/tabelas (separação por espaço, divisória ou cor; tabela vira ferramenta com busca, filtro e ordenação), cards (margens folgadas; borda no escuro, fundo no claro), inputs, abas (novas visões sem lotar a sidebar).
6. Microinterações sutis e úteis (hover mostra valor/% no gráfico, escurece as outras barras). UI otimista: remover/concluir na hora, assumindo sucesso.

## 07 Kole Jain - Every UI/UX Concept Explained in Under 10 Minutes (EcbgbKtOELY)
1. Affordances e signifiers: a UI explica como funciona sem instrução: container agrupa o que é relacionado, selecionado fica destacado, cinza = inativo, estados de hover/pressionado, item de nav ativo, tooltips.
2. Hierarquia visual: tamanho, posição e cor. Mais importante em cima, maior, com mais contraste; imagens ajudam a escanear; ícones e linhas mostram fluxo (origem -> destino) sem texto. O contraste entre pequeno e grande é o que cria hierarquia.
3. Grid e espaçamento: 12 colunas desktop, 8 tablet, 4 mobile são guias, não leis. Espaço em branco importa mais. Grid de 4pt (múltiplos de 4). Exemplo: 32px entre itens de uma seção e agrupar o que anda junto.
4. Tipografia: uma família sans basta. Texto grande: letter-spacing -2% a -3%, line-height 110-120%. Landing: até ~6 tamanhos com grande variação; dashboard: quase nada acima de 24px.
5. Cor: comece com uma primária (marca); versões claras para fundo, escuras para texto -> rampa de cor. Semânticas: azul confiança, vermelho perigo, amarelo aviso, verde sucesso. Cor com propósito, não decoração.
6. Modo escuro: borda clara com menos contraste; card mais claro que o fundo (não há sombra); chips menos saturados e mais escuros; pode usar fundos roxos/verdes/vermelhos profundos, não só azul-marinho ou cinza.
7. Sombras: quase sempre fortes demais; menos opacidade, mais blur. Card pede pouca, popover pede mais. Se a sombra é a primeira coisa que você nota, está errada.
8. Ícones e botões: ícone do tamanho da line-height (ex.: 24px) e texto mais junto. Link de sidebar = ghost button. Padding: largura ~2x a altura.
9. Feedback e estados: toda ação tem resposta. Botão: padrão, hover, pressionado, desativado (+ carregando). Input: foco, erro com borda vermelha e mensagem, aviso.
10. Microinterações: feedback a mais (ex.: chip "Copiado" que sobe ao copiar).
11. Overlays: texto sobre imagem com degradê linear ou blur progressivo, não camada sólida.

## 08 UserActive - 5 Dashboard Must-Haves: Exceptional SaaS Design (s-ChEnU9k4I)
1. Personalização: usuário adiciona/remove widgets e reorganiza (arrastar e soltar), modo de edição visível ao lado das ações principais; múltiplos layouts para tarefas diferentes. (Para B2B; em app simples, avalie se vale a complexidade.)
2. Tempo real: dado atualizado onde decisões dependem dele (vendas, estoque, tráfego).
3. Upsell não intrusivo: widgets que mostram o valor de recursos premium, ajudando e não empurrando.
4. Suporte dentro do app: ponto fixo e fácil de achar com base de conhecimento, contato com atendimento, "sugerir recurso" e página de status.
5. Onboarding: checklist de passos-chave que leva a ações reais; opcional, minimizável e dispensável, com opção de retomar depois.

## 09 DesignCourse (Gary Simon) - Go from VIBE DESIGNS to PRO DESIGN - 2 TIPS (pg-37Yh_A50)
1. Referências reais: até profissionais buscam inspiração no começo de cada projeto. Prefira bibliotecas de apps reais e funcionando (Mobbin: ~1.100 apps, 500 mil telas, 200 mil fluxos) a vitrines com designs irreais. Em seções de recursos (landing), não use só cards com título e texto: ilustre com o próprio produto (mockups interativos, animações do app).
2. Movimento: quase todo projeto ganha com algum movimento; o segredo é saber quando usar e quando não. CSS (keyframes/transitions) é o mais leve; canvas (Rive, Spline) para efeitos ricos. Animações ligadas ao scroll e sequências em hover/clique em landing pages. Saber o nome das ferramentas (Framer Motion, Rive) permite pedir isso bem para a IA.

## 10 Kole Jain - How to think like a GENIUS UI/UX designer (HE4rLEQpiXY)
1. Intenção do usuário: comece pelo que a pessoa quer fazer, não pela estética; funcionalidade só cresce quando a intenção cresce. Fontes, cores e ícones mudam a estética, quase nada da função. Pode haver mais de uma intenção (buscar x navegar).
2. Layouts conhecidos: 30+ anos de web criaram expectativas: informação de cima para baixo e da esquerda para a direita, navegação no topo, CTA chamativo e fácil de achar. Respeite isso e diferencie com detalhes (micro-interação, recurso único).
3. Referências: bibliotecas curadas de fluxos e componentes reais em vez de baixar dezenas de apps.
4. Conteúdo: (a) decidir o que exibir pela interação (o essencial para escanear primeiro, detalhes no clique); (b) estruturar para casos reais: truncar nomes longos, fundo circular atrás de ícone sobre imagem para garantir contraste.
5. Animações funcionais: só se trazem clareza ou função (menu que abre quando faltam espaço, busca que expande ao clicar). Divulgação progressiva. "Carregar mais" > rolagem infinita (controle e acesso ao rodapé). Botões quase sempre com pequena animação; scrolljacking raramente ou nunca.
6. Design system: dá replicabilidade e velocidade; deve refletir o time (leve para startup, denso tipo Material para escala). É uma linguagem compartilhada: quebre a regra só com intenção.

