# Fundamentos visuais

## Affordances e sinais

A interface deve explicar como funciona sem precisar de instrução:

- **Container em volta de itens** diz que eles estão relacionados.
- **Fundo destacado** diz que o item está selecionado.
- **Texto cinza** diz que está inativo.
- **Mudança no hover** diz que dá para clicar.

Os sinais que toda interface precisa ter:
- estado de botão pressionado
- destaque no item ativo do menu
- hover em tudo que é clicável
- tooltips

Se você precisa escrever "clique aqui para...", o sinal está faltando.

## Hierarquia visual

Você tem três ferramentas: **tamanho**, **posição** e **cor**. Hierarquia é diferença: entre pequeno e grande, entre colorido e neutro, entre pesado e leve.

- O mais importante fica em cima, maior, mais pesado ou colorido.
- Informação de apoio (data, hora, local) fica menor e mais apagada, abaixo do principal.
- O valor que a pessoa procura (preço, saldo) pode ir em cima à direita, com destaque de cor ou peso.
- **Imagens** ajudam a escanear. **Ícones e linhas** mostram fluxo (de → para) sem precisar de texto.
- Num card, diminua o que importa menos (o nome do plano) e aumente o que importa mais (o preço por mês).

## Grid e layout

- **Colunas** (12 no computador, 8 no tablet, 4 no celular) são guias, não leis. São mais úteis em conteúdo que se repete (galerias, listas, painéis) e para a tela se adaptar a outros tamanhos.
- **Dashboards e apps seguem o grid à risca**, porque ocupam a tela inteira. Landing pages podem ter mais liberdade.
- **Espaço em branco importa mais que o grid.** Deixe respirar.
- **Fluxo de leitura:** de cima para baixo e da esquerda para a direita. É o que as pessoas esperam depois de 30 anos de web.

## Espaçamento

Use múltiplos de 4 porque sempre dá para dividir por dois, e isso mantém a consistência.

```css
--espaco-1: 4px;   /* ícone e texto */
--espaco-2: 8px;   /* rótulo e valor */
--espaco-3: 12px;  /* linhas de lista */
--espaco-4: 16px;  /* dentro de uma seção */
--espaco-5: 24px;  /* respiro de card */
--espaco-6: 32px;  /* entre seções */
--espaco-7: 48px;  /* topo de página, entre blocos grandes */
```

- **Agrupe pela proximidade.** O que anda junto fica perto (título e subtítulo), e o que é de outro grupo fica longe. Isso é hierarquia também.
- **Nada de valores soltos** (10px, 18px, 20px). Se um espaço "não funciona", mude o agrupamento, não invente um número.

## Tipografia

- **Uma família sans** resolve quase tudo (Inter, Geist, Manrope, SF, Satoshi...). Use duas no máximo, uma para título e outra para texto, e só se a de título tiver personalidade de verdade e combinar com o negócio. Não gaste tempo demais escolhendo fonte.
- **Texto grande** (títulos e números de destaque): espaço entre letras de −2% a −3% e altura de linha de 110% a 120%. Isso sozinho deixa o título com cara profissional.
- **Texto corrido:** altura de linha de 1,4 a 1,6. Linha com 60 a 75 caracteres no máximo.
- **Quantidade de tamanhos:**
  - Landing page: até uns 6 tamanhos, com saltos grandes (por exemplo, 14, 16, 20, 32, 48 e 64).
  - Dashboard e app: tamanhos menores e mais próximos, com quase nada acima de 22 a 24px dentro das seções. Exemplo de escala: 12 ou 13, 14, 16, 18 ou 20, 22 ou 24.
  - App de celular com um número protagonista (saldo, meta): ele pode ter 40 a 48px. Diminua o símbolo de moeda e os centavos para cerca de 50%, para caber em 360px sem quebrar linha.
- **Números:** `font-variant-numeric: tabular-nums` em qualquer valor que se compara ou se alinha.
- **Pesos:** dois ou três (400, 500 e 600 ou 700). Nada de negrito no meio de frase como ênfase.

## Ícones

- **Uma biblioteca só**, com traço consistente: Lucide, Phosphor, Tabler ou Heroicons. Nada de emoji na interface.
- **Tamanho igual à altura da linha do texto ao lado:** 20px com texto de 14px e 24px com texto de 16px. A maioria das interfaces geradas usa ícone grande demais.
- **Ícone sobre imagem** precisa de um círculo de fundo, para garantir contraste.
- **Ícone sem texto** sempre leva tooltip e `aria-label`.

## Botões

- **Hierarquia:**
  - Primário: preenchido com a cor de ação.
  - Secundário: só o contorno, ou fundo neutro.
  - Ghost: sem fundo até o hover. Os links da sidebar são ghost buttons.
- **Uma ação primária por tela.** Primário e secundário lado a lado é comum (por exemplo, "Começar" e "Ver como funciona").
- **Proporção:** largura de pelo menos 2× a altura (padding horizontal generoso). Altura mínima de 40px no computador e 44px no celular.
- **Estados:** veja `componentes-e-estados.md`.

## Sombras e profundidade

- **No tema claro:** sombra com pouca opacidade e bastante blur.
  - Card leva pouca ou nenhuma sombra.
  - Popover, menu e modal levam mais, porque estão por cima de outro conteúdo.
  - Dá para usar sombra interna e externa juntas para botões com relevo, mas com parcimônia.
- **No tema escuro:** a sombra quase não aparece. A profundidade vem do card ser mais claro que o fundo.
- **Teste:** se a sombra é a primeira coisa que você nota, ela está forte demais.

## Bordas e cantos

- **Raio consistente** e com poucos valores:
  - campo e item interno: 8 a 12px
  - card e diálogo: 12 a 20px
  - botão e chip em formato pílula: 999px
- **Cantos concêntricos:** o raio de fora é igual ao raio de dentro somado ao espaço entre os dois. Um card de 20px com um campo dentro a 8px da borda leva o campo com 12px.
- **Separar sem caixa:** as alternativas são espaço, linha de 1px e cor de fundo. Nem tudo precisa de borda.

## Texto sobre imagem

Não use uma camada sólida escura por cima da foto inteira. Use um degradê linear que vai da imagem para um fundo legível, ou um blur progressivo por cima do degradê.

## Conteúdo real

- **Desenhe com dados reais**, não com o "conteúdo perfeito": nome curto, número redondo, foto clara.
- **Teste os casos difíceis:**
  - nome muito longo
  - valor com 7 dígitos
  - lista vazia
  - lista com 500 itens
  - imagem muito clara por trás de um ícone branco
