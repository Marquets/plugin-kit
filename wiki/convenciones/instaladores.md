---
title: Instaladores
type: convencion
updated: 2026-12-29
tags: [instalador, macos]
---

# Instaladores

Script: `Instaladores/crear-instaladores.sh`, en el Mac del estudio y todavía fuera de git.
Empaqueta plugins **ya compilados**: Mellotron, Omnichord, Visual Mixer y Alignoli.

- Exige binarios universales (arm64 y x86_64). [[vinyl-drums]] y [[cr-78]] son solo arm64: no pasarían.
- Los `.pkg` no están firmados. macOS puede bloquearlos: Ajustes del Sistema > Privacidad y seguridad > Abrir igualmente.
- Mellotron y Omnichord llevan los samples dentro, así que el `.pkg` tampoco se publica. Ver [[samples]].
- Después de instalar, reabrir el DAW o volver a escanear.

Fallo conocido: [[instalador-sigue-copia-vieja]]
