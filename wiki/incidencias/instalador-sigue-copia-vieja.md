---
title: El instalador sigue una copia vieja
type: incidencia
updated: 2026-12-29
tags: [instalador, macos]
---

# El instalador sigue una copia vieja

**Síntoma:** el `.pkg` termina bien, pero el plugin nuevo no está en `/Library/Audio/Plug-Ins`.

**Causa:** por defecto, macOS trata el bundle como reubicable. Si encuentra otra copia con el mismo id en otra carpeta, la sobrescribe allí.

**Arreglo:** `BundleIsRelocatable` a `false` en el plist de componentes antes de `pkgbuild`. `crear-instaladores.sh` ya lo hace.

**Otra causa con el mismo síntoma:** el DAW sigue abierto. Ableton reutiliza el plugin que ya cargó, aunque se quite de la pista y se vuelva a poner. Hay que cerrarlo del todo. La versión cargada sale en su `Log.txt`.

Relacionado: [[instaladores]]
