---
title: Omnichord
type: plugin
updated: 2026-12-29
tags: [plugin, sampler]
---

# Omnichord

Repo: `Marquets/omnichord`. El plugin está en `JUCE_Plugin/`. VST3 y Standalone, versión 1.0.2.

## Parámetros

| Id | Rango | Inicial |
|---|---|---|
| `masterVolume` | 0 a 1 | 0.8 |
| `chordVolume`, `strumVolume` | 0 a 1 | 1 |
| `rhythmVolume` | 0 a 1 | 0, y se fuerza a 0 al arrancar |
| `rhythmTempo` | 0.5 a 4 | 1 |
| `tone` | 0 a 1 | 1 |
| `reverb` | 0 a 1 | 0 |
| `chorus`, `echo`, `tremolo` | 0 a 1 | 0 |
| `echoTime` | 1/8, 1/8 dot, 1/4 | 1/8 dot |
| `rhythmIndex` | Rock, Waltz, Slow Rock, Latin, Fox Trot, Swing | Rock |
| `memory`, `tempoSync` | sí/no | sí |
| `multiOutput` | sí/no | no |

Cuatro salidas estéreo: Main, Chords, Strum y Rhythm. Las tres últimas vienen desactivadas. Con `multiOutput`, la parte cuya salida no esté habilitada en el DAW suena por Main. Ver [[multi-out-salidas-apagadas]].

## Efectos

`Source/Effects.h` (tremolo, chorus y echo, en ese orden) y `Source/Plate.h` (reverb). Test: `cmake --build build-micro --target OmnichordTests`.

- Tremolo, chorus y echo van en acordes y cuerdas, no en el ritmo. Cada parte tiene los suyos, así que funcionan también con salidas separadas.
- El echo sigue el tempo del DAW con DAW TEMPO; sin él, `rhythmTempo` x 120 BPM. Si el tiempo pasa de 2 s, repite a la mitad.
- Con los tres a 0 el sonido es idéntico, muestra a muestra, al de la 1.0.1.
- La reverb es propia desde la 1.0.2: la de JUCE sonaba metálica. `juce::Reverb` duplicaba el nivel aunque `reverb` fuera 0; el motor conserva ese x2 (`applyGain(2.0f)`) para que las sesiones guardadas no bajen de volumen. Con `reverb` a más de 0, las sesiones antiguas suenan distinto.
- Las fórmulas están repetidas en `UI/index.html`, que dibuja las gráficas.

## Samples

27 acordes, una carpeta por acorde: `<acorde>-chord.wav` y las notas `<acorde>0.wav` a `<acorde>11.wav`. Los ritmos van en `rhythm/`.

Faltan `eb-chord.wav` y `g-chord.wav`: para esos dos acordes el motor toca tres notas sueltas. También falta `bb11.wav`: la última cuerda de Bb no suena.

## Presets

`~/Documents/Omnichord/Presets`, distinto de [[mellotron]].

## Pendiente

- El `.pkg` 1.0.0 aún se cierra con MULTI-OUT. Falta el instalador 1.0.2; la versión va escrita a mano en `crear-instaladores.sh`.
- Con salidas separadas, `tone` y `reverb` solo afectan a los acordes. Decidir si es lo que se quiere.
- `OmnichordEngine.cpp` lleva dos rutas `/Users/estudio/...` escritas a mano para buscar samples.

Relacionado: [[interfaz-micro]], [[compilar]], [[samples]]
