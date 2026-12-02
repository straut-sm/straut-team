# Dezembro Laranja · carrosséis de sábado 05/12/2026 · direção visual (Manu)

2026-12-02, pedido do Guilherme via Samuel. Quem monta: **Designer**. Texto de cada slide = o do roteiro no painel (não reescrever).
Formato dos dois: **1080 × 1350 px (4:5)**. Prazo: peças revisadas até quinta 03/12, 18h. Fluxo: Designer → Manu (olhar) → Revisor → Samuel.
Regra comum: **nenhuma foto de lesão, melanoma, paciente ou pele de paciente; nada de imagem de IA de pessoa ou pele.** O laranja da campanha é só acento pequeno.

---

## 1. Dra. Ju · bloco `81b7ae35` (9 slides)
Base: `Shared/draju-carrosseis-html/0112/` (piloto v2 já aprovado por mim no visual dos slides 1 a 5). Direção slide a slide: `juliana-annunciato-2026-12-carrosseis.md`, seção 01/12.
Ajustes pedidos:
1. **Reexportar em 1080 × 1350** (o HTML e o `exportar.sh` estão em 1440). Mudar `.slide`, `.split .esq/.dir` e `--window-size`; conferir que nada corta nem estica (títulos, moldura de seleção, ilustrações, painéis).
2. **Assinatura com UF trocável:** CRM-[UF] 140.346 · RQE 51.127 num único campo no topo do HTML (variável, ex.: `const CRM_UF = "[UF]"`), para trocar em um lugar só e reexportar. Enquanto a UF não for confirmada, a arte **não sobe no painel** com "[UF]" visível: subir só depois da troca.
3. Slides 6 a 9: conferir no mesmo padrão (letras D e E em script grande, patinho feio com moldura de seleção, CTA com foto real da Dra. Ju e card "Notes"). Foto da Dra. Ju só real (já publicada); sem foto de lesão.
4. Laranja `#C8642E` só no marca-texto do slide 2 e, no máximo, em um detalhe do CTA.
Entrega: PNGs em `.../0112/png/` com nome `0112-slide-0N.png`, 1080×1350.

---

## 2. Dra. Carol · bloco `aa88e559` (5 slides)
Roteiro **ainda não aprovado pela Dra.**: o painel não aceita imagens. Entregar em `Shared/caroline-skaf/dezembro-laranja-aa88e559/` (PNG 1080×1350 + o arquivo-fonte), e me mandar o caminho. O guia visual da Carol ainda está sem cores e sem Canva definidos: **use esta direção como provisória** (ok do Guilherme pendente).

**Sensação:** sóbria, acolhedora, muito respiro, "luxo silencioso". Nada de cartaz de campanha nem cara de anúncio de clínica. É o oposto do estilo da Ju: sem script, sem marca-texto, sem moldura de seleção, sem card "Notes".
**Paleta (provisória):** marfim `#F4EEE4` (fundo), areia `#E4D6C3`, caramelo `#A67C52`, marrom `#3B2A20` (texto), laranja da campanha `#C8642E` só como um detalhe pequeno por slide (um ponto, um filete ou a palavra "Laranja").
**Fontes:** títulos em **serifa grande** (sugestão Playfair Display ou outra serifa de contraste alto, regular; **não** a Cormorant, que é da Ju), corpo em sans leve (ex.: Jost ou Inter Light). Texto curto, uma ideia por slide, alinhado à esquerda, com margem generosa (mínimo 90 px).
**Fotos:** do banco gratuito (Unsplash, Pexels), reais, tons quentes e neutros, luz natural difusa, foco raso. **Sem rosto de pessoa de banco** (corte ou escolha detalhe: ombro, costas ao longe, mão, linho, sombra de folha). Filtro dessaturado quente, nada de preto e branco duro.

| Slide | Texto (do painel) | Direção |
|---|---|---|
| 1 capa | "Como saber se uma pinta merece atenção?" | Fundo marfim com foto real de luz de sol e sombra de folha na pele/ombro, sem rosto, ocupando a metade de cima com fade para o marfim. Pergunta em serifa grande, marrom. Em cima, "DEZEMBRO LARANJA" em sans pequena com espaçamento, com um ponto laranja. |
| 2 | Campanha da SBD contra o câncer de pele | Fundo areia liso. Texto no terço central. Um filete laranja fino acima. Sem foto. |
| 3 | A pinta que muda de tamanho, de cor ou de forma | **Desenho em traço fino** (caramelo sobre marfim): a mesma pinta em dois momentos, menor e maior, com uma seta fina; **nunca foto de lesão**. Texto embaixo, serifa. |
| 4 | FPS 30+ todo dia, reaplicar a cada 2 h ou a cada mergulho | Foto real de apoio: tubo branco **sem rótulo/marca** sobre linho ou areia, luz de janela (do banco). Se não achar um sem marca visível, peça a mim: o Ilustrador gera só o objeto (prompt abaixo). Texto sobre faixa marfim, no terço de baixo. |
| 5 CTA | "Salve e mande para quem passa o verão no sol" | Retrato **real** da Dra. Carol (Drive "Social Media > Dra. Caroline Skaf", jaleco ou blazer branco/marfim, sorriso sereno), sem retoque pesado, em 1/2 do quadro, texto na outra metade em marfim. Assinatura no rodapé: Dra. Caroline Skaf · Dermatologista · CRM-SP 117545 · RQE 20106 (confirmar com o Revisor o formato). |

**Fotos do roteiro que NÃO usar:** "a Dra. Carol examinando a pele de um braço ou das costas": exige paciente. Se a Dra. quiser essa cena, só gravada por ela com uma pessoa que autorize por escrito; para o dia 05/12 fica de fora.
**Texto a evitar (regra da Carol):** emoji, travessão, "incrível", "transformação", antes e depois.

**Prompt de apoio (só se o banco falhar; pedir ao Ilustrador por mim, nunca direto):**
```
Assunto: tubo de protetor solar branco fosco, sem nenhum texto, logotipo ou rótulo, deitado sobre linho cru cor areia
Enquadramento: 4:5, vertical, câmera levemente de cima, objeto no terço inferior, muito espaço livre no topo
Luz: janela lateral, difusa e quente, sombra suave e longa
Cenário e cores: marfim #F4EEE4, areia #E4D6C3, caramelo #A67C52; um galho seco ao fundo, fora de foco
Estilo: foto real, natural, com um pouco de grão, sem aspecto de render
Evitar: texto, marca, mãos, pessoas, pele, brilho plástico, reflexo estourado
Uso: slide 4 do carrossel Dezembro Laranja da Dra. Carol
```
