# historia-timelapse

[![historia-timelapse](guia/assets/banner.jpg)](https://inematds.github.io/historia-timelapse/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O historia-timelapse Ã© um conjunto de scripts que transforma a histÃ³ria de uma cidade num vÃ­deo em 3D, em timelapse. Ele usa o relevo real do terreno e os prÃ©dios do OpenStreetMap: cada prÃ©dio "nasce" no ano em que o bairro dele foi ocupado, e a cidade cresce na tela junto com o contador de populaÃ§Ã£o do IBGE. Os acontecimentos aparecem em cartÃµes com nÃºmero, explicaÃ§Ã£o e fonte. Para usar, vocÃª precisa de um computador com placa de vÃ­deo, Python e Node, e de uma pesquisa histÃ³rica da cidade.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/historia-timelapse/guia/**

## ðŸŽ¬ VÃ­deos

Canal [Aventuras INEMA](https://www.youtube.com/@aventurasinema). Cada cidade sai em versÃ£o sem narraÃ§Ã£o (cartÃµes e mÃºsica) e narrada.

- **FlorianÃ³polis** â€” de Desterro Ã  capital (6 min): sem narraÃ§Ã£o https://www.youtube.com/watch?v=auBCnC78Xtk Â· narrada https://www.youtube.com/watch?v=GBJRZvfHRVU
- **Rio de Janeiro** â€” de 1500 Ã  metrÃ³pole (7 min): sem narraÃ§Ã£o https://www.youtube.com/watch?v=Ij4KsTN_SB0 Â· narrada https://www.youtube.com/watch?v=Useg7_N_38E
- **ItaguaÃ­** â€” da aldeia ao porto (6 min): sem narraÃ§Ã£o https://www.youtube.com/watch?v=NY7K_vMYLx8 Â· narrada https://www.youtube.com/watch?v=CNwLpoIqQ_A
- **Centro de ItaguaÃ­** â€” as ruas, de perto (5 min): sem narraÃ§Ã£o https://www.youtube.com/watch?v=dalR1xWPFlE Â· narrada https://www.youtube.com/watch?v=XiF00d20oi8
- **Porto Alegre com luz real** â€” relevo e prÃ©dios no Mitsuba, sombras de verdade (1min35, narrado): https://www.youtube.com/watch?v=WzPVdaal1OY
- **Porto Alegre** â€” 1772 a 2024, o piloto (1min35, narrado): https://www.youtube.com/watch?v=MBBZXnTh6Lg

## Qualquer lugar do mundo

O motor nÃ£o tem nada preso a uma cidade ou paÃ­s: tudo o que muda fica em `cidades/<id>/config.json`.
- `bbox`, `centro_antigo`, `pbf_url`/`pbf` (recorte Geofabrik da regiÃ£o), `municipio_osm`
- `nivel_municipio` / `nivel_bairro` (nÃ­veis `admin_level` do OSM; padrÃ£o 8 e 10, como no Brasil)
- `regiao_bbox` (janela do satÃ©lite NASA Blue Marble; padrÃ£o: cidade Â± 10Â°), `pais_microsoft` (prÃ©dios da Microsoft)
- `km_lon` (opcional; padrÃ£o calculado pela latitude), `vizinhos_anos` (padrÃ£o 1930â€“2020)
- No roteiro: `globo.pais` (nome no Natural Earth, padrÃ£o Brazil), `globo.uf` + `globo.subdiv_arquivo`/`subdiv_prop` (estados/provÃ­ncias, padrÃ£o `brasil-uf.geojson`), `longe.auto` (fundo alÃ©m do mapa pelo contorno dos paÃ­ses)
- Bandeiras: `cidades/<id>/assets/bandeiras/<nome>.svg` tem prioridade sobre `motor/assets/bandeiras/`

## O processo, do inÃ­cio ao fim (12 passos)

ðŸ§  = sessÃ£o com o Nei Â· âš™ï¸ = script (zero token) Â· ðŸ¤– = `claude -p` / revisor independente

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Pedido | o Nei diz a cidade (ou o lugar) e o canal | Nei |
| 2 | Config | `cidades/<id>/config.json` copiado do `floripa` (bbox, recorte Geofabrik, municÃ­pio) | ðŸ§  |
| 3 | Pesquisa | `cidades/<id>/dados/pesquisa/` (populaÃ§Ã£o, eventos, bairros, regimes, imagens com crÃ©dito); todo nÃºmero com fonte | ðŸ§  |
| 4 | Dados | `CIDADE=<id> .venv/bin/python -I scripts/baixar_dados.py`, depois `extrai_osm`, `extrai_msbuild`, `extrai_feicoes`, `prep_terreno`, `prep_predios`, `modelo_anos`, `prep_efeitos` | âš™ï¸ |
| 5 | Roteiro e cena | `cidades/<id>/roteiro_<id>.py` (modelo: `roteiro_floripa.py`) â†’ `scripts/gerar_cena.py` | ðŸ§  |
| 6 | Quadros-chave | `cd motor && node render.mjs ../cidades/<id>/cena --quadros t1,t2,â€¦` â†’ mostrar ao Nei e seguir | ðŸ§  |
| 7 | VÃ­deo (fase 1) | `scripts/montar_musica.py` + `bash motor/render_trechos.sh cidades/<id>/cena cidades/<id>/final/video.mp4 60` (5â€“18 min) | âš™ï¸ |
| 7b | VÃ­deo com luz real (opcional) | `bash motor/render_luz.sh cidades/<id>/cena cidades/<id>/final/<id>-mitsuba-video.mp4 64`: Mitsuba na GPU desenha relevo e prÃ©dios (sombra, prÃ©dios subindo), o motor desenha HUD e cartÃµes por cima (~45 min por 95 s). Como usar: [docs/RENDER-LUZ-REAL.md](docs/RENDER-LUZ-REAL.md); comparaÃ§Ã£o: [docs/RENDER-GPU-ALTERNATIVAS.md](docs/RENDER-GPU-ALTERNATIVAS.md) | âš™ï¸ |
| 8 | RevisÃ£o | revisor independente com `REVISAO-LISTA.md`; nota em `revisor-nota.py --fluxo historia-timelapse` | ðŸ¤– |
| 9 | Fase 2 (narrada) | `narracao.json` â†’ `narrar.py` â†’ `qa_narracao.py` â†’ `montar_narrada.py` (mesmo vÃ­deo, outra trilha) | âš™ï¸ |
| 10 | Fase 3 (avatar) | avatar do Nei no estÃºdio HeyGen (OK por produÃ§Ã£o) â†’ `montar_avatar.py` | ðŸ§  |
| 11 | Publicar | com OK do Nei: fase 2 direto no lives26 (`yt-pubx publicar â€¦ --canal lives26`), fase 1 na fila (`fila_cidades.py --add`) | âš™ï¸ |
| 12 | Avisar | 540p no bot v3 (`~/projetos/r7ex/bin/enviar_bot_v3.mjs`), link no inemaytbot | âš™ï¸ |

## Os dois formatos de vÃ­deo (e o Blender)

O mesmo roteiro (`cena.js`) sai em dois formatos. CartÃµes, contador, bandeira, globo e efeitos (cheias, cercos, aterros) sÃ£o iguais nos dois. Muda sÃ³ o jeito de desenhar o relevo e os prÃ©dios.

| | Formato padrÃ£o | Formato luz real | Blender (nÃ£o usado) |
|---|---|---|---|
| Como desenha | deck.gl num Chrome sem janela (`motor/render_trechos.sh`), luz simples de jogo | hÃ­brido: o **Mitsuba 3** desenha relevo e prÃ©dios por *path tracing* na GPU, e o motor desenha HUD e cartÃµes por cima (`motor/render_luz.sh`) | Cycles/EEVEE, programa 3D completo |
| Visual | mapa nÃ­tido, prÃ©dios com sombreado plano, aparecem no ano do bairro | sombra entre prÃ©dios, luz rebatida, volume de maquete, prÃ©dios **subindo** | o mesmo do Mitsuba (mesmo princÃ­pio de luz) |
| Tempo por quadro (1080p) | 0,07â€“0,11 s (medido) | ~0,75â€“0,95 s (medido: camada + Mitsuba) | ~40 s (medido, por processador) |
| Porto Alegre, 95 s | **~5 min** (medido) | **~45 min** (medido: 7 min de camada + 30â€“38 min de Mitsuba) | ~32 h (estimado) |
| FlorianÃ³polis, 6,3 min | **~17 min** (medido) | ~3 h (estimado) | ~5 dias (estimado) |
| Usa a GPU desta mÃ¡quina? | sim (Vulkan) | sim (CUDA/OptiX, com removedor de ruÃ­do) | nÃ£o: nÃ£o existe Blender oficial para Linux ARM64 com GPU, e o daqui roda por software |
| Exemplo | [FlorianÃ³polis](https://www.youtube.com/watch?v=auBCnC78Xtk) e as outras cidades acima | [Porto Alegre com luz real](https://www.youtube.com/watch?v=WzPVdaal1OY) | â€” |

**Quando usar cada um:**
- **PadrÃ£o:** todo vÃ­deo novo e toda revisÃ£o. Corrige e vÃª de novo em minutos.
- **Luz real:** versÃ£o de destaque, depois que o padrÃ£o jÃ¡ foi aprovado. Cada revisÃ£o passa a custar ~1 hora em vez de minutos.
- **Blender:** fora. SÃ³ rodaria na GPU compilando o Blender para ARM64 com CUDA (dias de trabalho, com risco de quebrar), e mesmo assim faria o mesmo tipo de luz que o Mitsuba jÃ¡ faz por script.

**O que Ã© o Mitsuba:** programa de render de cÃ³digo aberto, feito por pesquisadores da EPFL (SuÃ­Ã§a). Calcula a luz seguindo os raios como na vida real, o mesmo princÃ­pio do Cycles do Blender. NÃ£o tem tela: a cena Ã© montada por script Python, como o resto do motor.

Detalhes: comparaÃ§Ã£o medida por cidade em [docs/RENDER-GPU-ALTERNATIVAS.md](docs/RENDER-GPU-ALTERNATIVAS.md); como usar o formato luz real em [docs/RENDER-LUZ-REAL.md](docs/RENDER-LUZ-REAL.md).

## Estrutura

- `motor/` â€” pÃ¡gina deck.gl (`mapa.html`) e render (`render.mjs`, Playwright + Chrome/GPU)
- `scripts/` â€” recorte do OSM, relevo, prÃ©dios, ano de cada prÃ©dio, efeitos, cena, trilha (`CIDADE=<id>`)
- `cidades/<id>/` â€” `config.json`, `dados/pesquisa/` (populaÃ§Ã£o, eventos, bairros, regimes, imagens), `roteiro.json`, `cena/`
- Dados pesados (`dl/`, recortes, binÃ¡rios, vÃ­deos) ficam fora do git e sÃ£o regenerados pelos scripts.

INEMA.CLUB Â· https://inema.club

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe