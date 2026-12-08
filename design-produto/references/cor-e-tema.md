# Cor e tema

## Princípios

1. **Nunca deixe a IA escolher as cores.** Ela vai para tons vivos que não combinam entre si: degradê roxo-azul, neon, cinco cores de destaque. Defina a paleta com o usuário.
2. **Cor com propósito, não decoração.** Num dashboard, a cor vem do dado. Na landing page dá para ter mais liberdade.
3. **Paleta curta:**
   - uma cor primária (a da marca)
   - neutros (fundo, superfície, texto, linha)
   - cores semânticas
   - no máximo uma cor de apoio
4. **Proporção 60-30-10:** 60% neutros, 30% cor de texto ou secundária, 10% destaque. O destaque raro é o que faz ele chamar atenção.
5. **Escolha pelo negócio:** cores que vêm do logo, do ambiente e do produto, não da moda.
6. **Quente ou frio, não os dois sem querer.** Fundo creme com marca azul-marinho e detalhe terracota parece três apps diferentes. Escolha a temperatura dos neutros de acordo com a cor da marca.

## Montando a paleta a partir de uma cor

1. **Cor primária** (marca).
2. **Rampa da primária:** versões claras (para fundo de chip e destaque suave) e escuras (para texto sobre o claro e para o hover). Mais ou menos 10 passos, do 50 ao 900.
3. **Neutros** com um leve toque da primária (cinza levemente esverdeado, azulado ou quente), em vez de cinza puro. Isso dá identidade sem cor demais.
4. **Semânticas,** com o mesmo significado no app inteiro:

| Cor | Significado |
|---|---|
| Verde | sucesso, entrou dinheiro, pago, positivo |
| Vermelho | erro, perigo, vencido, ação destrutiva |
| Amarelo ou âmbar | atenção, vence em breve, aviso |
| Azul | informação ou confiança (só se não for a cor da marca, para não confundir com link) |

**Se o vermelho quer dizer "perdido" num lugar, ele não pode querer dizer "pendente" em outro.**

5. **Valor negativo, como um gasto,** não precisa de cor própria. A cor do texto com "−" na frente basta. Pintar todo gasto de vermelho deixa a tela alarmante. Guarde o vermelho para o que é problema de verdade.

## Contraste (WCAG AA)

- Texto normal: **4,5:1** com o fundo.
- Texto grande (24px ou mais, ou 18,66px em negrito) e componentes (ícones, borda de campo, foco): **3:1**.
- **Calcule, não chute.** Confira cada par texto/fundo e cada botão contra o fundo, nos dois temas.
- **Cor clara e viva** (lima, amarelo, ciano) quase nunca serve como texto sobre fundo claro. Use como fundo, com texto escuro da mesma família por cima.

## Modo escuro

- **O fundo não precisa ser preto puro** (`#000`). Use um quase preto ou um tom bem escuro da família da marca (verde, roxo ou vinho profundos, não só azul-marinho ou cinza). Preto puro com texto branco puro cansa a vista.
- **O texto não precisa ser branco puro.** Um branco levemente tingido (`#EDEDEA`, por exemplo) é mais confortável.
- **Profundidade sem sombra:** o card é um passo mais claro que o fundo (por exemplo, fundo `#111111` e card `#1B1B1A`).
- **Borda** com bem menos contraste que no claro. Borda clara demais no escuro fica chamativa.
- **Chips e badges:** diminua a saturação e o brilho do fundo e deixe o texto mais claro, para criar hierarquia. A cor viva do tema claro grita no escuro.
- **A cor de ação geralmente inverte:** botão escuro com texto claro no tema claro vira botão claro (ou na cor da marca mais clara) com texto escuro no tema escuro.
- **Preferência de borda:** muitos designers usam contorno nos cards do modo escuro e cor de fundo nos do modo claro.

## Modelo de tokens

Use `light-dark()` com `color-scheme: light dark`. Cada token tem os dois valores e o tema segue o aparelho, ou um `data-theme` forçado no `<html>`.

```css
:root {
  color-scheme: light dark;

  /* marca */
  --cor-marca: #DDF27A;           /* troque pela sua */
  --cor-marca-texto: #2F3A05;     /* texto sobre a marca */

  /* neutros */
  --cor-fundo:       light-dark(#F3F3F1, #111111);
  --cor-superficie:  light-dark(#FFFFFF, #1B1B1A);
  --cor-texto:       light-dark(#141414, #EDEDEA);
  --cor-apagado:     light-dark(#63635E, #A3A39D);
  --cor-linha:       light-dark(#E5E5E1, #2A2A28);
  --cor-campo-borda: light-dark(#8A8A84, #6E6E68);  /* 3:1 com o fundo */

  /* ação */
  --cor-botao:       light-dark(#141414, #DDF27A);
  --cor-botao-texto: light-dark(#FFFFFF, #1A2003);
  --cor-destaque:    light-dark(#141414, #DDF27A);  /* links e foco */

  /* semânticas */
  --cor-sucesso: light-dark(#2E7D4A, #7ED3A2);
  --cor-atencao: light-dark(#8A5A0B, #F2C46B);
  --cor-erro:    light-dark(#B42318, #FFB4AB);
}
html[data-theme='light'] { color-scheme: light; }
html[data-theme='dark']  { color-scheme: dark; }
```

**Regras dos tokens:**
- Nenhum hex fora do `:root`.
- Nenhum token definido que não é usado.
- Nome pelo papel (`--cor-texto`), não pela cor (`--cinza-900`), exceto na paleta base.
- Escreva as regras de uso como comentário no topo do arquivo de tokens. Por exemplo: "lima nunca é texto sobre fundo claro".

## Escolhendo a paleta com o usuário

1. Pergunte o negócio, o público e o clima que ele quer passar (calmo, sério, divertido, premium, jovem).
2. Mostre de 3 a 4 direções **aplicadas a uma tela real do produto** (um card com número, um chip e um botão), cada uma com claro e escuro. Paleta solta em quadradinhos engana.
3. Mantenha a direção escolhida do começo ao fim. Para mudar, pergunte antes.
