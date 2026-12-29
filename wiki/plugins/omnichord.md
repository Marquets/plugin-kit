---
title: Omnichord
type: plugin
updated: 2026-12-29
tags: [plugin, sampler]
---

# Omnichord

Repo: `Marquets/omnichord`. El plugin está en `JUCE_Plugin/`. VST3 y Standalone, versión 1.0.1.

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

Cuatro salidas estéreo: Main, Chords, Strum y Rhythm. Las tres últimas vienen desactivadas. Con `multiOutput`, la parte cuya salida no esté habilitada en el DAW suena por Main. Ver [[multi-out-salidas-apagadas]].

## Samples

27 acordes, una carpeta por acorde: `<acorde>-chord.wav` y las notas `<acorde>0.wav` a `<acorde>11.wav`. Los ritmos van en `rhythm/`.

## Presets

`~/Documents/Omnichord/Presets`, distinto de [[mellotron]].

## Pendiente

- El `.pkg` 1.0.0 y el plugin instalado en el Mac del estudio aún se cierran con MULTI-OUT. Falta el instalador 1.0.1; la versión va escrita a mano en `crear-instaladores.sh`.
- Con salidas separadas, `tone` y `reverb` solo afectan a los acordes. Decidir si es lo que se quiere.
- `OmnichordEngine.cpp` lleva dos rutas `/Users/estudio/...` escritas a mano para buscar samples.

Relacionado: [[interfaz-micro]], [[compilar]], [[samples]]
