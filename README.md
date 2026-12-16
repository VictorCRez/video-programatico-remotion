# Vídeo programático com Remotion

Vitrine de um anúncio vertical (9:16, 30 s, 1080x1920, 30 fps) feito **inteiramente em código** com Remotion.

## O que foi automatizado
| Etapa | Como |
|---|---|
| Cenas e legendas | Componentes React/TypeScript (balões de chat, indicador de digitação, destaques, zona segura de rede social) |
| Oferta e prazo | Um único arquivo de configuração; trocar o texto não exige reeditar o vídeo |
| Locução e efeitos | Scripts Python (síntese de voz e efeitos sonoros gerados por código) |
| Masterização | Script que normaliza o áudio para -14 LUFS |
| Entrega | Renderização H.264 por linha de comando, capa gerada como composição própria |

## Por que código em vez de editor
Versionar o vídeo no Git permite revisar mudanças, reaproveitar componentes em outras peças e regerar o material quando a oferta muda.

## Stack
Remotion, React, TypeScript, Python, ffmpeg.
