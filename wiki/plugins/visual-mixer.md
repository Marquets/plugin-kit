---
title: Visual Mixer
type: plugin
updated: 2026-12-29
tags: [plugin, herramienta]
---

# Visual Mixer

Repo: `Marquets/visual-mixer`. AU, VST3 y Standalone, versión 0.1.0. Moderniza el TFG original.

Una instancia por pista; cada pista es una esfera (tamaño = volumen, posición = pan). La del máster analiza la mezcla.

- Interfaz en React (`ui/`), incrustada como un solo HTML. **Antes de compilar con CMake hay que generar `ui/dist`**, que no está en git.
- JUCE va en `libs/JUCE`, tampoco en git. Otros plugins usan esa copia: ver [[compilar]].
