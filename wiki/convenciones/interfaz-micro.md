---
title: Interfaz micro
type: convencion
updated: 2026-12-29
tags: [interfaz, juce]
---

# Interfaz micro

Página web dentro de un `WebBrowserComponent` de JUCE 8. La usan [[mellotron]] y [[omnichord]] con archivos **idénticos**; solo cambian `index.html` y la clase derivada de `MicroEditor`. Un arreglo en un archivo común hay que llevarlo a los dos plugins hasta que vivan en `plugin-kit`.

| Archivo | Qué hace |
|---|---|
| `Source/MicroEditor.h` | Aloja la página y la sincroniza con los parámetros |
| `Source/Presets.h` | Guarda y carga los presets, un XML por preset |
| `UI/assets/juce-bridge.js` | El otro lado del puente. Fuera del plugin no hace nada y la página es una maqueta |
| `UI/assets/micro.js`, `micro.css` | Controles: `m-knob`, `m-fader`, `m-seg`, `m-check`, `m-step` |
| `UI/assets/skins.js` | Temas de color comunes |
| `UI/assets/alive.js`, `alive.css` | Franjas y tramas animadas |

## El puente

- **Página a plugin:** evento `ui` con `{ type, value }`. Tipos comunes: `ready`, `param`, `begin`, `end`, `preset`, `skin`, `save`. Los demás llegan a `handleAction`.
- **Plugin a página:** evento `state`, revisado 30 veces por segundo y enviado solo si cambia. Lo propio de cada plugin va en `addLiveState`.
- El `id` de un control es el id del parámetro.
- Hasta que llega el primer `state`, los controles tienen valores de maqueta y no se envían al plugin.

## Reglas

- Cada gráfico mide algo real. Nada de códigos ni cifras de adorno.
- Tiny5 para palabras, Roboto Mono para números.
- Unidades solo si el código las define.
- Las animaciones respetan `prefers-reduced-motion`.
- Un archivo web nuevo hay que añadirlo a `juce_add_binary_data` en el `CMakeLists.txt`. Se sirve por nombre, sin carpeta: dos archivos no pueden llamarse igual.

El tema elegido se guarda en `~/Library/Application Support/Marquets/<Plugin>.settings`, no en el preset.
