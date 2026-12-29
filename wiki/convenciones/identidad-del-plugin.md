---
title: Identidad del plugin
type: convencion
updated: 2026-12-29
tags: [juce, compatibilidad]
---

# Identidad del plugin

El DAW reconoce el plugin por estos códigos. Si cambian, las sesiones guardadas dejan de encontrarlo.

| | Fabricante | Plugin | Bundle id |
|---|---|---|---|
| [[mellotron]] | `Manu` | `M1l2` | `com.yourcompany.Mellotron` |
| [[omnichord]] | `Mrqt` | `Omni` | `com.yourcompany.Omnichord` |
| [[visual-mixer]] | `Mgpx` | `Vmix` | sin definir en CMake |
| [[alignoli]] | `Algl` | `Algn` | `com.alignoli.Alignoli` |
| [[vinyl-drums]], [[cr-78]] | por anotar | por anotar | por anotar |

- Los ids de parámetros tampoco se cambian: los usan sesiones, presets y la interfaz.
- `com.yourcompany` es el valor de ejemplo. Si se quiere corregir, mejor antes de repartir los plugins.
- Para un plugin nuevo: fabricante `Mrqt`, un código de plugin sin usar y un bundle id propio.
