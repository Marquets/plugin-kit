---
title: Cierre con MULTI-OUT y salidas apagadas
type: incidencia
updated: 2026-12-29
tags: [incidencia, juce, buses]
---

# Cierre con MULTI-OUT y salidas apagadas

**Síntoma:** [[omnichord]] 1.0.0 se cierra al activar MULTI-OUT. En pluginval (nivel 5), al probar la automatización.

**Causa:** `getBusBuffer` de una salida deshabilitada devuelve un buffer de 0 canales, y se escribía en él. Además, las salidas extra no se vaciaban antes de sumar.

**Arreglo (1.0.1):** la parte sin salida habilitada va a Main, se vacía todo el buffer al empezar y Main no se puede desactivar.

**Para otros plugins:** antes de escribir en una salida extra, comprobar `getBus(false, i)->isEnabled()`. Pasar pluginval a nivel 5 antes de publicar.
