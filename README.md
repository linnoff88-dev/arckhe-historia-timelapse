# historia-timelapse

[![historia-timelapse](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O historia-timelapse êÂ© um conjunto de scripts que transforma a histêÂ³ria de uma cidade num vêÂ­deo em 3D, em timelapse. Ele usa o relevo real do terreno e os prêÂ©dios do OpenStreetMap: cada prêÂ©dio "nasce" no ano em que o bairro dele foi ocupado, e a cidade cresce na tela junto com o contador de populaêÂ§êÂ£o do IBGE. Os acontecimentos aparecem em cartêÂµes com nêÂºmero, explicaêÂ§êÂ£o e fonte. Para usar, vocêÂª precisa de um computador com placa de vêÂ­deo, Python e Node, e de uma pesquisa histêÂ³rica da cidade.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

## ê°Å¸Å½Â¬ VêÂ­deos

Canal [Aventuras ARCKHê](https://www.youtube.com/@aventurasARCKHê). Cada cidade sai em versêÂ£o sem narraêÂ§êÂ£o (cartêÂµes e mêÂºsica) e narrada.

- **FlorianêÂ³polis** ê¢â¬â de Desterro êÂ  capital (6 min): sem narraêÂ§êÂ£o https://www.youtube.com/watch?v=auBCnC78Xtk êÂ· narrada https://www.youtube.com/watch?v=GBJRZvfHRVU
- **Rio de Janeiro** ê¢â¬â de 1500 êÂ  metrêÂ³pole (7 min): sem narraêÂ§êÂ£o https://www.youtube.com/watch?v=Ij4KsTN_SB0 êÂ· narrada https://www.youtube.com/watch?v=Useg7_N_38E
- **ItaguaêÂ­** ê¢â¬â da aldeia ao porto (6 min): sem narraêÂ§êÂ£o https://www.youtube.com/watch?v=NY7K_vMYLx8 êÂ· narrada https://www.youtube.com/watch?v=CNwLpoIqQ_A
- **Centro de ItaguaêÂ­** ê¢â¬â as ruas, de perto (5 min): sem narraêÂ§êÂ£o https://www.youtube.com/watch?v=dalR1xWPFlE êÂ· narrada https://www.youtube.com/watch?v=XiF00d20oi8
- **Porto Alegre com luz real** ê¢â¬â relevo e prêÂ©dios no Mitsuba, sombras de verdade (1min35, narrado): https://www.youtube.com/watch?v=WzPVdaal1OY
- **Porto Alegre** ê¢â¬â 1772 a 2024, o piloto (1min35, narrado): https://www.youtube.com/watch?v=MBBZXnTh6Lg

## Qualquer lugar do mundo

O motor nêÂ£o tem nada preso a uma cidade ou paêÂ­s: tudo o que muda fica em `cidades/<id>/config.json`.
- `bbox`, `centro_antigo`, `pbf_url`/`pbf` (recorte Geofabrik da regiêÂ£o), `municipio_osm`
- `nivel_municipio` / `nivel_bairro` (nêÂ­veis `admin_level` do OSM; padrêÂ£o 8 e 10, como no Brasil)
- `regiao_bbox` (janela do satêÂ©lite NASA Blue Marble; padrêÂ£o: cidade êÂ± 10êÂ°), `pais_microsoft` (prêÂ©dios da Microsoft)
- `km_lon` (opcional; padrêÂ£o calculado pela latitude), `vizinhos_anos` (padrêÂ£o 1930ê¢â¬â2020)
- No roteiro: `globo.pais` (nome no Natural Earth, padrêÂ£o Brazil), `globo.uf` + `globo.subdiv_arquivo`/`subdiv_prop` (estados/provêÂ­ncias, padrêÂ£o `brasil-uf.geojson`), `longe.auto` (fundo alêÂ©m do mapa pelo contorno dos paêÂ­ses)
- Bandeiras: `cidades/<id>/assets/bandeiras/<nome>.svg` tem prioridade sobre `motor/assets/bandeiras/`

## O processo, do inêÂ­cio ao fim (12 passos)

ê°Å¸Â§Â  = sessêÂ£o com o Nei êÂ· ê¢Å¡â¢ê¯Â¸Â = script (zero token) êÂ· ê°Å¸Â¤â = `claude -p` / revisor independente

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Pedido | o Nei diz a cidade (ou o lugar) e o canal | Nei |
| 2 | Config | `cidades/<id>/config.json` copiado do `floripa` (bbox, recorte Geofabrik, municêÂ­pio) | ê°Å¸Â§Â  |
| 3 | Pesquisa | `cidades/<id>/dados/pesquisa/` (populaêÂ§êÂ£o, eventos, bairros, regimes, imagens com crêÂ©dito); todo nêÂºmero com fonte | ê°Å¸Â§Â  |
| 4 | Dados | `CIDADE=<id> .venv/bin/python -I scripts/baixar_dados.py`, depois `extrai_osm`, `extrai_msbuild`, `extrai_feicoes`, `prep_terreno`, `prep_predios`, `modelo_anos`, `prep_efeitos` | ê¢Å¡â¢ê¯Â¸Â |
| 5 | Roteiro e cena | `cidades/<id>/roteiro_<id>.py` (modelo: `roteiro_floripa.py`) ê¢â â `scripts/gerar_cena.py` | ê°Å¸Â§Â  |
| 6 | Quadros-chave | `cd motor && node render.mjs ../cidades/<id>/cena --quadros t1,t2,ê¢â¬Â¦` ê¢â â mostrar ao Nei e seguir | ê°Å¸Â§Â  |
| 7 | VêÂ­deo (fase 1) | `scripts/montar_musica.py` + `bash motor/render_trechos.sh cidades/<id>/cena cidades/<id>/final/video.mp4 60` (5ê¢â¬â18 min) | ê¢Å¡â¢ê¯Â¸Â |
| 7b | VêÂ­deo com luz real (opcional) | `bash motor/render_luz.sh cidades/<id>/cena cidades/<id>/final/<id>-mitsuba-video.mp4 64`: Mitsuba na GPU desenha relevo e prêÂ©dios (sombra, prêÂ©dios subindo), o motor desenha HUD e cartêÂµes por cima (~45 min por 95 s). Como usar: [docs/RENDER-LUZ-REAL.md](docs/RENDER-LUZ-REAL.md); comparaêÂ§êÂ£o: [docs/RENDER-GPU-ALTERNATIVAS.md](docs/RENDER-GPU-ALTERNATIVAS.md) | ê¢Å¡â¢ê¯Â¸Â |
| 8 | RevisêÂ£o | revisor independente com `REVISAO-LISTA.md`; nota em `revisor-nota.py --fluxo historia-timelapse` | ê°Å¸Â¤â |
| 9 | Fase 2 (narrada) | `narracao.json` ê¢â â `narrar.py` ê¢â â `qa_narracao.py` ê¢â â `montar_narrada.py` (mesmo vêÂ­deo, outra trilha) | ê¢Å¡â¢ê¯Â¸Â |
| 10 | Fase 3 (avatar) | avatar do Nei no estêÂºdio HeyGen (OK por produêÂ§êÂ£o) ê¢â â `montar_avatar.py` | ê°Å¸Â§Â  |
| 11 | Publicar | com OK do Nei: fase 2 direto no lives26 (`yt-pubx publicar ê¢â¬Â¦ --canal lives26`), fase 1 na fila (`fila_cidades.py --add`) | ê¢Å¡â¢ê¯Â¸Â |
| 12 | Avisar | 540p no bot v3 (`~/projetos/r7ex/bin/enviar_bot_v3.mjs`), link no ARCKHêytbot | ê¢Å¡â¢ê¯Â¸Â |

## Os dois formatos de vêÂ­deo (e o Blender)

O mesmo roteiro (`cena.js`) sai em dois formatos. CartêÂµes, contador, bandeira, globo e efeitos (cheias, cercos, aterros) sêÂ£o iguais nos dois. Muda sêÂ³ o jeito de desenhar o relevo e os prêÂ©dios.

| | Formato padrêÂ£o | Formato luz real | Blender (nêÂ£o usado) |
|---|---|---|---|
| Como desenha | deck.gl num Chrome sem janela (`motor/render_trechos.sh`), luz simples de jogo | hêÂ­brido: o **Mitsuba 3** desenha relevo e prêÂ©dios por *path tracing* na GPU, e o motor desenha HUD e cartêÂµes por cima (`motor/render_luz.sh`) | Cycles/EEVEE, programa 3D completo |
| Visual | mapa nêÂ­tido, prêÂ©dios com sombreado plano, aparecem no ano do bairro | sombra entre prêÂ©dios, luz rebatida, volume de maquete, prêÂ©dios **subindo** | o mesmo do Mitsuba (mesmo princêÂ­pio de luz) |
| Tempo por quadro (1080p) | 0,07ê¢â¬â0,11 s (medido) | ~0,75ê¢â¬â0,95 s (medido: camada + Mitsuba) | ~40 s (medido, por processador) |
| Porto Alegre, 95 s | **~5 min** (medido) | **~45 min** (medido: 7 min de camada + 30ê¢â¬â38 min de Mitsuba) | ~32 h (estimado) |
| FlorianêÂ³polis, 6,3 min | **~17 min** (medido) | ~3 h (estimado) | ~5 dias (estimado) |
| Usa a GPU desta mêÂ¡quina? | sim (Vulkan) | sim (CUDA/OptiX, com removedor de ruêÂ­do) | nêÂ£o: nêÂ£o existe Blender oficial para Linux ARM64 com GPU, e o daqui roda por software |
| Exemplo | [FlorianêÂ³polis](https://www.youtube.com/watch?v=auBCnC78Xtk) e as outras cidades acima | [Porto Alegre com luz real](https://www.youtube.com/watch?v=WzPVdaal1OY) | ê¢â¬â |

**Quando usar cada um:**
- **PadrêÂ£o:** todo vêÂ­deo novo e toda revisêÂ£o. Corrige e vêÂª de novo em minutos.
- **Luz real:** versêÂ£o de destaque, depois que o padrêÂ£o jêÂ¡ foi aprovado. Cada revisêÂ£o passa a custar ~1 hora em vez de minutos.
- **Blender:** fora. SêÂ³ rodaria na GPU compilando o Blender para ARM64 com CUDA (dias de trabalho, com risco de quebrar), e mesmo assim faria o mesmo tipo de luz que o Mitsuba jêÂ¡ faz por script.

**O que êÂ© o Mitsuba:** programa de render de cêÂ³digo aberto, feito por pesquisadores da EPFL (SuêÂ­êÂ§a). Calcula a luz seguindo os raios como na vida real, o mesmo princêÂ­pio do Cycles do Blender. NêÂ£o tem tela: a cena êÂ© montada por script Python, como o resto do motor.

Detalhes: comparaêÂ§êÂ£o medida por cidade em [docs/RENDER-GPU-ALTERNATIVAS.md](docs/RENDER-GPU-ALTERNATIVAS.md); como usar o formato luz real em [docs/RENDER-LUZ-REAL.md](docs/RENDER-LUZ-REAL.md).

## Estrutura

- `motor/` ê¢â¬â pêÂ¡gina deck.gl (`mapa.html`) e render (`render.mjs`, Playwright + Chrome/GPU)
- `scripts/` ê¢â¬â recorte do OSM, relevo, prêÂ©dios, ano de cada prêÂ©dio, efeitos, cena, trilha (`CIDADE=<id>`)
- `cidades/<id>/` ê¢â¬â `config.json`, `dados/pesquisa/` (populaêÂ§êÂ£o, eventos, bairros, regimes, imagens), `roteiro.json`, `cena/`
- Dados pesados (`dl/`, recortes, binêÂ¡rios, vêÂ­deos) ficam fora do git e sêÂ£o regenerados pelos scripts.

ARCKHê AI êÂ· https://ARCKHê AI

---

Projeto adaptado da comunidade ARCKHê TDS - ARCKHÉe