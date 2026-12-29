---
title: Compilar
type: convencion
updated: 2026-12-29
tags: [build, juce]
---

# Compilar

Con CMake y JUCE 8.0.14. El diseño antiguo de [[mellotron]] y [[omnichord]] (`.jucer`, JUCE 7) se eliminó el 2026-12-29; [[alignoli]] aún conserva el suyo.

Desde `JUCE_Plugin/`:

```sh
cmake -B build-micro -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64" -DJUCE_DIR=/ruta/a/JUCE
cmake --build build-micro
```

`JUCE_DIR` hace falta en cualquier otro ordenador: por defecto apunta a `TFG Boosted/VisualMixer/libs/JUCE`, fuera del repo. No muevas esa carpeta: la usan también [[mellotron]], [[omnichord]] y [[alignoli]].

El instalador espera los binarios en `build-micro`. Ver [[instaladores]].
