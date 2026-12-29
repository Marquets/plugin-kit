---
title: Omnichord
type: plugin
updated: 2026-12-29
tags: [plugin, sampler]
---

# Omnichord

Repo: `Marquets/omnichord`. El plugin está en `JUCE_Plugin/`. VST3 y Standalone, versión 1.0.0.

## Parámetros

| Id | Rango | Inicial |
|---|---|---|
| `masterVolume` | 0 a 1 | 0.8 |
| `chordVolume`, `strumVolume` | 0 a 1 | 1 |
| `rhythmVolume` | 0 a 1 | 0, y se fuerza a 0 al arrancar |
| `rhythmTempo` | 0.5 a 4 | 1 |
| `tone` | 0 a 1 | 1 |
| `reverb` | 0 a 1 | 0 |
| `rhythmIndex` | Rock, Waltz, Slow Rock, Latin, Fox Trot, Swing | Rock |
| `memory`, `tempoSync` | sí/no | sí |
| `multiOutput` | sí/no | no |

Cuatro salidas estéreo: Main, Chords, Strum y Rhythm. Las tres últimas vienen desactivadas.

## Samples

27 acordes, una carpeta por acorde: `<acorde>-chord.wav` y las notas `<acorde>0.wav` a `<acorde>11.wav`. Los ritmos van en `rhythm/`.

## Presets

`~/Documents/Omnichord/Presets`, distinto de [[mellotron]].

## Pendiente

- **Se cierra en pluginval** (nivel 5, prueba de automatización, siempre). Ya pasaba en la versión del 2026-12-28. Causa sin investigar.
- `OmnichordEngine.cpp` lleva dos rutas `/Users/estudio/...` escritas a mano para buscar samples.

Relacionado: [[interfaz-micro]], [[compilar]], [[samples]]
