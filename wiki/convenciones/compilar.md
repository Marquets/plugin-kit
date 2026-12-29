---
title: Compilar
type: convencion
updated: 2026-12-29
tags: [build, juce]
---

# Compilar

[[mellotron]] y [[omnichord]] tienen dos proyectos con el mismo código:

| Proyecto | JUCE | Interfaz |
|---|---|---|
| `CMakeLists.txt` (`MICRO_UI=1`) | 8.0.14 | actual, web |
| `.jucer` | 7 | anterior, nativa |

El bueno es CMake. Desde `JUCE_Plugin/`:

```sh
cmake -B build-micro -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64" -DJUCE_DIR=/ruta/a/JUCE
cmake --build build-micro
```

`JUCE_DIR` hace falta en cualquier otro ordenador: por defecto apunta a `TFG Boosted/VisualMixer/libs/JUCE`, fuera del repo.

El instalador espera los binarios en `build-micro`. Ver [[instaladores]].
