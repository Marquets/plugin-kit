---
title: Wiki de la familia Marquets
type: indice
updated: 2026-12-29
tags: [meta]
---

# Wiki de la familia Marquets

Markdown con `[[enlaces]]`. Ábrela en Obsidian como bóveda (carpeta `wiki/`) o léela en un editor.
Los `[[enlaces]]` no funcionan al verla en la web de GitHub.

## Instrumentos: la familia principal

| Plugin | Qué es | Estado |
|---|---|---|
| [[mellotron]] | Teclado de cintas | En GitHub |
| [[omnichord]] | Acordes y cuerdas | En GitHub |
| [[vinyl-drums]] | Batería en vinilo | Código en el Mac de casa |
| [[cr-78]] | Caja de ritmos | Código en el Mac de casa |

## Herramientas: en pruebas

| Plugin | Qué es |
|---|---|
| [[visual-mixer]] | Mezclar viendo las pistas como esferas |
| [[alignoli]] | Alinear dobles de voz con una guía |

## Convenciones

- [[interfaz-micro]]: la interfaz web común y cómo habla con JUCE
- [[compilar]]: JUCE, CMake y los `.jucer` antiguos
- [[samples]]: dónde se buscan y qué no se puede subir
- [[identidad-del-plugin]]: códigos e ids que no se cambian
- [[instaladores]]: cómo se hacen los `.pkg`
- [[repos-y-git]]: qué entra en git y con qué identidad

## Incidencias

| Síntoma | Nota |
|---|---|
| El instalador termina bien, pero el DAW sigue cargando la versión vieja | [[instalador-sigue-copia-vieja]] |
| El plugin se cierra al activar varias salidas | [[multi-out-salidas-apagadas]] |

## Cómo añadir algo

| Tienes... | Va en... |
|---|---|
| Un dato de un solo plugin | su nota en `plugins/` |
| Algo que vale para dos o más | `convenciones/` |
| Un bug que costó tiempo | `incidencias/`, con una fila en la tabla de arriba |

Una nota por tema. Enlaza, no copies. Actualiza `updated` al editar.
