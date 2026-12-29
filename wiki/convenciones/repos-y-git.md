---
title: Repos y git
type: convencion
updated: 2026-12-29
tags: [git]
---

# Repos y git

Un repo por plugin y `plugin-kit` para lo común, todos en `github.com/Marquets`. Son públicos: lo que se sube lo ve cualquiera.

- **Fuera de git:** samples, builds, `JuceLibraryCode/`, `.pkg` y `.zip`. Revisa `git status` antes del primer commit.
- **Identidad:** el Mac del estudio firma por defecto con el correo de Heritage. En cada clon personal, configura `user.name` y `user.email` con `git config`, sin `--global`.
- **Heritage Audio:** su código, su wiki y sus recursos no entran aquí. Buscar el nombre no basta: antes de subir algo nuevo, compara también las imágenes y el código con sus repos.
- **Cuidado:** en el Mac del estudio, la carpeta personal entera es un repo git. Dentro de una carpeta sin repo propio, `git add` actúa sobre ese. Compruébalo con `git rev-parse --show-toplevel`.
