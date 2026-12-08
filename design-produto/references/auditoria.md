# Auditoria de uma interface que já existe

Use quando o usuário diz que a interface está "poluída", "bagunçada", "com cara de IA" ou pede um redesign.

## Passo 1: ler antes de opinar

- Leia os tokens (cores, fontes, espaçamentos), os componentes base e as telas principais. Comece pela tela inicial.
- Se houver um style guide, Figma ou prints, use também. Nunca avalie de memória.
- Liste as telas e, para cada uma, os blocos que ela mostra, na ordem.

## Passo 2: diagnosticar

Para cada tela principal, responda:

1. **Intenção e decisão:** qual a pergunta que esta tela responde? Ela responde em 5 segundos?
2. **Tipo:** a tela mistura operacional, estratégico e analítico?
3. **Contagem:** quantos blocos? Quantos números no topo? Quantas cores de destaque? Quantos tamanhos de fonte?
4. **Repetição:** que números e informações aparecem em mais de um lugar, na tela ou no app?
5. **Peso:** tudo tem o mesmo peso visual (todo bloco é um card igual)?
6. **Texto:** quantos parágrafos explicativos fixos existem?
7. **Ações:** quantos botões visíveis por linha ou card? Qual é a ação principal?
8. **Formulários:** quantos campos aparecem de uma vez? Quais poderiam esperar?
9. **Estados:** existem estado vazio, de carregamento, de erro, tooltips e aviso de salvo?
10. **Sinais de "feito por IA":** passe pela lista do `SKILL.md`.

Confira também os tokens:
- cor solta (hex fora do `:root`)
- tokens que ninguém usa
- mistura de cores quentes e frias sem intenção
- cor de destaque igual à cor de link
- gasto ou valor negativo com cor de ação
- contraste abaixo de 4,5:1

## Passo 3: relatório

Entregue em linguagem simples, nesta ordem:

1. **O que está deixando poluído:** de 3 a 6 problemas, do maior para o menor, cada um com o exemplo concreto do projeto (arquivo e trecho, ou nome da tela).
2. **Como resolver:** a regra geral e o que muda em cada tela.
3. **Decisões que são do usuário:** por exemplo, a paleta ou o que é prioridade. Pergunte com opções e marque uma como recomendada.

## Passo 4: plano de correção em fases

Fases independentes, cada uma testável. Rode lint e testes no fim de cada fase.

1. **Tokens:** paleta, temas claro e escuro, escala de espaçamento e tipografia. Apague as cores que sobrarem.
2. **Fundamentos:** ícones, botões, raios, sombras.
3. **Sinais de IA:** degradês, repetição, cards inúteis, ações secundárias no "⋯".
4. **Tela inicial:** um número principal, um insight, poucos números secundários e o que precisa de atenção. O resto vai para as páginas certas.
5. **Outras telas,** uma de cada vez.
6. **Navegação:** nomes claros, grupos, item ativo.
7. **Textos de ajuda e estados vazios.**
8. **Estados, listas e movimento.**
9. **Ideias novas** (métricas próprias, insights que precisam de dados novos): só com aprovação.

**Regras do plano:**
- Não mude regra de negócio nem a API num redesign visual.
- Não apague funcionalidade: mova ou recolha.
- Se um teste procura um texto que mudou, atualize o teste junto.

## Passo 5: conferir

- Abra cada tela nos dois temas, a 360px e a 1280px.
- Confira o contraste calculado.
- Passe pela checklist do `SKILL.md`.
- Mostre o antes e o depois.
