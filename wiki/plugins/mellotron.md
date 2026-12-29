---
title: Mellotron
type: plugin
updated: 2026-12-29
tags: [plugin, sampler]
---

# Mellotron

Repo: `Marquets/Mellotron`. El plugin está en `JUCE_Plugin/`; el resto es la versión para Daisy Seed y el emulador web.
VST3 y Standalone, versión 1.0.0.

## Parámetros

| Id | Rango | Inicial | En pantalla |
|---|---|---|---|
| `mix` | 0 a 1 | 0.5 | mezcla entre A y B |
| `pitch` | 0 a 1 | 0.5 | `(p - 0.5) * 36` semitonos |
| `tone` | 0 a 1 | 1 | corte `200 * 60^t` Hz (200 Hz a 12 kHz) |
| `volume` | 0 a 1 | 0.8 | % |
| `reverb` | 0 a 1 | 0 | % |
| `flutter` | 0 a 1 | 0 | ±% |
| `saturation` | 0 a 1 | 0 | ganancia `1 + 2s` |
| `instA`, `instB` | lista | 11 y 9 | instrumento de cada lado |

16 voces por lado. Teclado en pantalla de G2 a F5, las notas que hay en cada carpeta de samples.

## Presets

`~/Library/Mellotron/Presets`: el código usa `userApplicationDataDirectory`, que en macOS es `~/Library`.

## Pendiente

- El repo es público y su rama `develop` contiene 783 WAV. Decidir si pasa a privado. Ver [[samples]].
- Hay cambios locales sin commit en el Mac del estudio (visto el 2026-12-29).
- `parameterChanged` llama a `loadInstruments`, que lee de disco. Sin comprobar: si el DAW automatiza `instA` o `instB`, podría ejecutarse en el hilo de audio.

Relacionado: [[interfaz-micro]], [[compilar]], [[identidad-del-plugin]]
