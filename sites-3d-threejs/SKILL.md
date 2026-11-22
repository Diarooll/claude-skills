---
name: "sites-3d-threejs"
description: "Criar sites 3D ao vivo (Next.js + three.js) com objeto procedural, metal físico, luz de estúdio, câmera guiada por scroll e vista explodida. Use para 'site 3D', 'scroll 3D', 'hero 3D'."
---

# Sites 3D ao vivo (three.js + Next.js)

Base: guia "Build 3D websites that run live" (@uijonah / Parallel Studios).

Ideia central: nenhum vídeo, nenhum modelo baixado. O objeto é **código**, iluminado como estúdio fotográfico e dirigido pelo scroll. Renderiza ao vivo no dispositivo, então reage a cursor, tilt, scroll e toque. Site inteiro ~320 kB, 0 vídeos, 1 canvas.

## Quatro camadas
1. **Geometria**: cada peça construída por código.
2. **Materiais**: metal e vidro físicos.
3. **Luz**: um estúdio dentro da cena.
4. **Direção**: o scroll move a câmera.

## Fluxo (9 passos)

### 1. Escolha um objeto e um verbo
- Objeto: muitas peças, metal/vidro/pedra, algo que dá vontade de segurar (câmera, lente, fone, sintetizador, motor, perfume, isqueiro).
- Verbo: físico, de um dedo, muda o objeto (segurar para ligar, girar para abrir, puxar para separar, inclinar para iluminar).
- Antes de codar: (A) liste cada peça com tamanho real em **milímetros**; (B) defina o frame do screenshot de thumbnail; (C) escreva a história do scroll em 5 batidas: hero, close-up, apart (explodido), around, back together.
- Se o usuário não informou objeto/verbo, pergunte (ou proponha 2–3 opções).

### 2. Um canvas atrás, a história na frente
- `npx create-next-app@latest`, `npm i three`, `npm i -D @types/three`.
- three.js puro (sem react-three-fiber): uma classe de engine totalmente controlada.
- Estrutura:
```tsx
<main className="relative overflow-x-clip">
  <canvas className="fixed inset-0 z-0" />   {/* mundo 3D */}
  <div className="relative z-10">           {/* história */}
    <Hero /><Closeup /><Apart /><Outro />
  </div>
</main>
```
- **Regra:** use `overflow-x: clip`, nunca `hidden` (hidden vira scroll box e quebra `position: sticky`).

### 3. Construa cada peça por código
1. Formas 2D simples (círculo, cápsula, etc., via signed-distance).
2. Funda as formas com suavização (fillet em mm) e trace o contorno (marching squares).
3. Extrude com bevel polido.
```ts
const plate = smooth(1.2, circle(0,0,3), capsule(0,0,12,4,1.1), circle(12,4,2))
const outline = traceLoops(plate)
new THREE.ExtrudeGeometry(outline, { depth, bevelEnabled: true, bevelSize: 0.05 })
```
- **Regra:** bevel de 0.05 mm é a diferença entre CAD e luxo. A luz vive nas bordas.
- Peças redondas: perfis de lathe desenhados **anti-horário** (faces apontam para a direita do caminho), senão renderizam do avesso.

### 4. Materiais: metal é espelho, acabamento é a marca
- Use `MeshPhysicalMaterial`. Em metal, a cor é só o tom do reflexo; `roughness` define polido vs. acetinado.
```ts
const satin = new THREE.MeshPhysicalMaterial({
  color: "#a6a29c", metalness: 1, roughness: 0.3,
  anisotropy: 0.8, anisotropyMap: brushed, // gerado por código
})
mesh.material = [satin, polished] // face, depois bevel
```
- Texturas de escovado geradas no boot (circular, radial, listrada); anisotropia estica o brilho ao longo delas.
- Especiais: `iridescence` (aço com calor), `clearcoat` (laca), `ior` (gemas).
- **Regra:** dois materiais por peça: face plana + borda. Esse contraste lê como caro.

### 5. Ilumine como fotógrafo
- Monte um mini estúdio na cena e converta em environment com PMREM: sala escura, 1 softbox principal off-axis, 2 strip lights (borda).
```ts
panel(22, 14, 3.2, [-22, 20, 20])   // softbox principal
panel(2.4, 34, 7, [30, 4, 12])      // strip light
scene.environment = pmrem.fromScene(studio).texture
scene.environmentRotation.set(y * .45, -x * .8, 0) // cursor gira o estúdio
```
- **Regra:** vidro reflete só o ambiente. Tire luzes diretas dele, senão aparece hotspot falso. Vidro: reflexo do environment somado de forma aditiva por cima.

### 6. Scroll dirige a câmera
- Lista de **cues** presos às seções da página; a engine interpola entre eles e suaviza (ease) a cada frame.
```ts
{ id: "hero",  at: 0,   shot: { frame: 52, polar: 14, offsetX: .17 } },
{ id: "close", at: .4,  shot: { frame: 12, timeScale: 1/12 } },
{ id: "apart", at: .92, shot: { frame: 80, polar: 60, explode: 1 } },
```
- **Regra:** enquadre por tamanho, não distância ("caber 52 mm na tela"). O mesmo cue funciona em celular e monitor.
- Revelações de texto: dirigidas pela posição do scroll, não por IntersectionObserver (pula batidas em frames pesados).

### 7. Desmonte na câmera (vista explodida)
- Cada peça tem `lift` e `order`: as de cima saem primeiro e voltam por último.
```ts
for (const p of parts) {
  const delay = (1 - p.order) * .42
  const t = ease((e - delay) / .58)
  p.obj.position.copy(p.base).addScaledVector(p.lift, t)
}
```
- Labels: projete pontos 3D para a tela a cada frame; empilhe em duas colunas com linhas-guia.
- **Modo blueprint:** um toggle troca todas as superfícies por arestas (prova instantânea de que é geometria, não vídeo).

### 8. Dê pulso (simule, não keyframe)
- Um único relógio comanda tudo:
```ts
time += dt * timeScale   // slow motion = uma multiplicação
pose(time)               // toda peça lê o mesmo relógio
if (beat !== lastBeat) sound.tick()
```
- Som com Web Audio: rajadas de ruído filtrado para cliques/toques. Zero arquivos de áudio.
- Interação "segurar" com anel de progresso; esse mesmo toque ativa áudio e tilt do celular (navegadores exigem gesto).
- Close-up com `timeScale = 1/12` = slow motion real.

### 9. Acabamento de filme, entrega leve
- Cadeia de pós: MSAA → HDR bloom (threshold alto, só brilhos) → ACES tone mapping → grain.
- Qualidade adaptativa: limite pixel ratio em 1.75 no celular; se fps < 40, reduza resolução e depois desligue o bloom.
- Sem engasgo: `compileAsync` de todos os shaders atrás do loader; peças extras pesadas só quando a página estiver ociosa.

## Cinco bugs conhecidos
1. Sticky parou de grudar → `overflow-x: clip` no wrapper.
2. Peças redondas do avesso → lathe anti-horário.
3. Hotspot no meio do vidro → vidro só reflete o environment, aditivo.
4. Revelações de texto falhando → dirigir pelo scroll.
5. Screenshots enganam → browser headless renderiza 3D a ~1 fps; julgue o movimento em celular real.

## Prompt-base (preencha [OBJETO] e [VERBO])
> Build a Next.js page with one fixed three.js canvas behind the content. The hero is a [OBJECT], built entirely from procedural geometry: 2D signed-distance shapes, traced and extruded with 0.05 mm polished bevels, in real millimetres. Materials: MeshPhysicalMaterial, metalness 1, anisotropic finishes generated as textures, satin faces with polished edges. Light it with a PMREM studio: dark room, one off-axis softbox, two strip lights. Rotate the environment with the cursor. Drive the camera from a scroll cue list. Add a staggered exploded view, two-column callouts, a blueprint toggle, a hold-to-[VERB] interaction with Web Audio sound, and post: bloom, ACES, grain. Screenshot every section and fix what looks off.

## Como trabalhar
- Siga a ordem dos passos; valide cada um (geometria → material → luz → câmera → explodir → pulso → pós).
- Mantenha unidades em mm e tudo procedural (sem GLB, sem vídeo, sem arquivo de áudio).
- Ao final, tire screenshot de cada seção e corrija o que estiver estranho, lembrando que headless não mede fps real.