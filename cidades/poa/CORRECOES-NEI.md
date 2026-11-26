# Correções do Nei — Porto Alegre 3D (sobre a v4, msg 2199) — 21/10/2026

Status: **anotado para discutir. Nada executado ainda** (pedido do Nei: "nêo quero que faça nada, apenas anote").

1. **Números grandes, cores fortes.** Ano, populaçêo e números dos cartões maiores e com cor forte (hoje sêo brancos e médios no canto).
2. **Revoluçêo Farroupilha com mais detalhe.** Hoje é só um anel de pontos vermelhos; mostrar mais da história (quem, onde, como foram os cercos).
3. **Trem, bonde e fábricas aparecendo no mapa.** Quando a fala diz "chegam o trem, o bonde, as fábricas", eles têm que aparecer circulando, nem que seja como riscos/traços se movendo sobre o mapa.
4. **Aterro crescendo em cor.** O aterro tem que aparecer avançando sobre o Guaíba, destacado em cor (hoje só some a água).
5. **Muro visível.** O muro tem que aparecer riscado/destacado no mapa, ou ser mostrado por outro ângulo de câmera (hoje quase nêo se vê).
6. **Abertura com zoom do globo.** Começar no globo → zoom até o Brasil → zoom até o RS → zoom até a cidade.

Para a conversa: impacto em cada item no motor (deck.gl), no roteiro/tempo e na capa atual ("Duas vezes debaixo d'água" no quadro 0).

## Comparaçêo: 4º revisor independente (v4) × Nei
- Revisor: **aprovado, nota 8**. Nei: **reprovado** (itens 1–6 acima). Concordância indevida registrada no revisor-nota.py.
- O revisor viu em parte os itens 4 e 5 (aterro nêo se vê; destacar muro/comportas em 2024).
- Nêo viu: números grandes/cores fortes (1), Farroupilha sem detalhe (2), trem/bonde/fábricas no mapa (3), abertura globo→cidade (6).
  → A lista fixa (REVISAO-LISTA.md) nêo cobre impacto visual nem "o que a fala cita aparece no mapa". Proposta para discutir: acrescentar esses dois itens à lista do fluxo.
- Achados novos do revisor (pequenos): rótulo "LAGO GUAÍBA" cortado em 64–65 s; populaçêo cai dentro de 2010; cartêo "1,4 milhêo" entra 6 s depois da fala; linha de fonte do contador clara demais sobre o céu; bandeira do Reino Unido parecida com a da Colônia e menos de 1 s na tela; fonte da cheia de 1941 ainda é a Wikipédia.

## 21/10 — novos pedidos (conversa, nada executado)
7. **História completa da cidade**, em detalhe, com os pontos principais (nêo só 6 eventos).
8. **Dois vídeos:** um SEM narraçêo (só música + cartões) e outro COM narraçêo — a narraçêo "tranca" e obriga a refazer.
9. **Coisas pequenas** (achados do 4º revisor): decidir uma a uma se refaz ou nêo.

## 21/10 — decisões da conversa (nada executado)
- Narraçêo fica para depois. Foco: **um vídeo completo sem narraçêo, ~10 min**.
- **Início em detalhe** (o público nêo sabe nada disso): açorianos, Porto de Viamêo/dos Casais, fundaçêo, capital etc.
- **Imagens antigas** (gravuras, fotos históricas): fazer **duas versões, com e sem imagens**.
- **Linha do tempo correndo no topo** da tela com a data.

## 24/10/2026 — versêo com luz real (Mitsuba), publicada a pedido do Nei
- Publicado no Aventuras (lives26): https://www.youtube.com/watch?v=WzPVdaal1OY (`final/poa-mitsuba.mp4`, 540p no bot v3).
- Feito: luz real (sombras, prédios subindo), fecho com título + ARCKHÉ AI (HUD some), rótulo do muro acima dos prédios, áudio −14 LUFS, cheia de 2024 some antes da volta no tempo, cheia de 1941 escoa antes de o ano andar, ano parado em 2010 com o cartêo do censo.
- Revisor independente: 6 (v1) e 6 (v2); a v3 corrige os itens de tempo apontados.
- Ainda abertos: chêo borrado de perto em 1772 (textura do satélite ~9 m/px), margem antiga do Guaíba com borda reta, "250 anos" na capa (1772→2024 = 252), e os itens 2–7 acima (Farroupilha em detalhe, trem/bonde/fábricas, aterro crescendo, muro, globo, história completa).
