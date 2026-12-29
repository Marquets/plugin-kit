---
title: Mellotron
type: plugin
updated: 2026-12-29
tags: [plugin, sampler]
---

# Mellotron

Repo: `Marquets/Mellotron`. El plugin está en `JUCE_Plugin/`; el resto es la versión para Daisy Seed y el emulador web.
VST3 y Standalone, versión 1.0.1. Rama de trabajo: `develop`. La versión del 2026-12-28, con el diseño antiguo incluido, está en `_mellotron-version-2026-12-28`, en el Mac del estudio.

## Parámetros

| Id | Rango | Inicial | En pantalla |
|---|---|---|---|
| `mix` | 0 a 1 | 0.5 | mezcla entre A y B |
| `pitch` | 0 a 1 | 0.5 | `(p - 0.5) * 36` semitonos |
| `tone` | 0 a 1 | 1 | corte `200 * 60^t` Hz (200 Hz a 12 kHz) |
| `volume` | 0 a 1 | 0.8 | % |
| `reverb` | 0 a 1 | 0 | % |
| `flutter` | 0 a 1 | 0 | ±% |
| `saturation` | 0 a 1 | 0 | ganancia `1 + 2s` |
| `instA`, `instB` | lista | 11 y 9 | instrumento de cada lado |

16 voces por lado. Teclado en pantalla de G2 a F5, las notas que hay en cada carpeta de samples.

## Sonidos propios

`Source/UserSounds.h`. Cada sonido es una carpeta en `~/Library/Mellotron/Sounds` con copias de los audios, llamadas por su nota (`C3.wav`, C4 = 60).

- Una carpeta con un solo archivo cubre todo el teclado; con varios, cada tecla usa el más cercano.
- La nota raíz es el nombre del archivo: cambiarla en pantalla lo renombra, y vale para todos los proyectos que usen ese sonido.
- Suenan 10 s como máximo, sin bucle.
- El sonido elegido se guarda por nombre en el estado (`userA`, `userB`), no en `instA` / `instB`, para no mover las automatizaciones. Mientras hay uno elegido, `instA` / `instB` no suenan aunque se automaticen.
- La sesión guarda el nombre, no el audio: en otro ordenador hay que copiar la carpeta. Si falta, sale "(missing)" y queda en silencio.
- Borrar desde la lista manda la carpeta a la Papelera.
- Test: `cmake --build build-micro --target MellotronTests`.

La carga va en un hilo aparte (`requestLoad`). Al exportar sin tiempo real, `processBlock` espera a que termine.

## Ventana plegable

1120 x 526 cerrada, 1120 x 800 abierta. Las medidas están repetidas en `UI/index.html` y `MellotronMicroEditor.h`. La página pide el cambio con `host('open', ...)` y se guarda en los ajustes del plugin.

Una web dentro de un plugin no ve la ruta de los archivos que se sueltan. `DropThrough.mm` hace que el arrastre pase a la ventana de JUCE, que sí la recibe. Solo macOS.

## Presets

`~/Library/Mellotron/Presets`: el código usa `userApplicationDataDirectory`, que en macOS es `~/Library`.

## Pendiente

- El emulador web (`marquets.github.io/Mellotron`) lee los 783 WAV de `Samples/` en la rama `develop`. No borrarlos ni pasar el repo a privado sin contar con que la web deja de sonar. Falta comprobar si se pueden distribuir. Ver [[samples]].
- Los presets se guardaban antes en `~/Library/Application Support/Mellotron/Presets`. Los de entonces no aparecen en la versión actual.
- Probar en un DAW el cambio de tamaño de la ventana y el arrastre desde el Finder: solo se han probado en una ventana suelta.

Relacionado: [[interfaz-micro]], [[compilar]], [[identidad-del-plugin]]
