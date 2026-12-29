---
title: Alignoli
type: plugin
updated: 2026-12-29
tags: [plugin, herramienta]
---

# Alignoli

Repo: `Marquets/alignoli`. VST3, versión 0.0.0.1. Alinea dobles de voz con una guía.

- `src/CMakeLists.txt`: interfaz actual, web. `src/Alignoli.jucer`: la anterior, nativa, que aún usan las pruebas (`test/PluginEndToEnd.cpp`).
- `prototype/`: el algoritmo en Python. Los audios y vectores de prueba no están en git; los generan sus scripts (sin comprobar en un clon limpio).
- Parte de la documentación está solo en el Mac del estudio, excluida en `.git/info/exclude`.
- Algunas rutas de `test/` apuntan al Mac del estudio.
