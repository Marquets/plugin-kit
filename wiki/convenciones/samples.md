---
title: Samples
type: convencion
updated: 2026-12-29
tags: [samples, licencias]
---

# Samples

**No se suben a git ni se publican**, tampoco dentro de un `.pkg`. Única excepción: `Samples/` de [[mellotron]], que usa su emulador web. Haz copia aparte: git no los guarda.

## Origen

| Plugin | Origen | ¿Se pueden distribuir? |
|---|---|---|
| [[vinyl-drums]], [[cr-78]] | Samples From Mars | No sin una licencia aparte. Solo uso personal |
| [[mellotron]] | por anotar | sin comprobar |
| [[omnichord]] | por anotar | sin comprobar |

## Dónde se buscan

La primera carpeta que exista:

| | Mellotron | Omnichord |
|---|---|---|
| 1 | `/Library/Application Support/Mellotron/Samples` | `/Library/Application Support/Omnichord/Samples` |
| 2 | `~/Music/Mellotron/Samples` | rutas del Mac del estudio |
| 3 | `Samples` junto al ejecutable | `Samples` junto al ejecutable |
| 4 | `Resources/Samples` del bundle | |

Si el plugin está instalado, gana la copia de `/Library`: cambiar un sample en la carpeta del proyecto no se oye.
Vinyl Drums lleva los sonidos dentro del plugin.
