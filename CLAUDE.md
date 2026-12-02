# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Comandos

El gestor de paquetes es npm (`package-lock.json`). Scripts de `package.json`:

- `npm run dev` — servidor de desarrollo de Next.js (http://localhost:3000)
- `npm run build` / `npm run start` — build de producción y servidor
- `npm run lint` — ESLint (configuración plana en `eslint.config.mjs`, Next core-web-vitals + TypeScript). **Actualmente falla con unos 18 errores, todos en `resources/templates/*.jsx`** (globales cargados desde scripts CDN que ESLint marca como no definidos). Para revisar código de la app, ejecuta el lint solo sobre `app/`.

No hay un runner de tests configurado: ni script de tests ni configuración de Jest/Vitest/Playwright. No asumas que existe un comando de tests; si se necesitan, hay que añadir uno explícitamente.

## Arquitectura

**Estado actual:** la app de Next.js en `app/` sigue siendo el scaffold sin modificar de `create-next-app` (`app/page.tsx` es un placeholder y `app/layout.tsx` aún tiene los metadatos "Create Next App"). La UI real de Arcade Vault todavía no se ha portado.

**La fuente de diseño está en `resources/templates/`.** Es un prototipo de navegador independiente, que la app de Next no importa:
- `Arcade Vault.html` carga React 18 UMD y Babel standalone desde unpkg, y ejecuta cada `.jsx` como un script `text/babel`. Los archivos comparten globales (no usan imports/exports), así que el orden de carga en el HTML importa.
- `app.jsx` contiene el shell de la app y el enrutamiento basado en hash: `route` es JSON dentro de `location.hash` (rutas: `biblioteca`, `detalle`, `player`, `salon`, `auth`).
- `data.jsx` contiene datos de prueba (`GAMES`, etc.) que leen el resto de pantallas.
- La persistencia es `localStorage`: `av_user` (sesión) y `av_scores` (puntajes, añadidos por `handleSaveScore`).
- `styles.css` (950 líneas) es el sistema visual del prototipo; `Arcade Vault.html` lo carga directamente.
- Portarlo a Next implica convertir los globales en módulos, reemplazar el enrutamiento por hash por rutas del App Router y mover los datos de prueba a fuentes reales. Trata el prototipo como la especificación de aspecto y comportamiento, no como código para enviar tal cual.
- `resources/__MACOSX/` son metadatos de un zip; ignóralos.

**Configuración de Next (`next.config.ts`)** activa `experimental.agentFeedback`, `cacheComponents` y `partialPrefetching`, y conecta Tailwind v4 a Turbopack para `*.css` mediante una regla personalizada. Lee `node_modules/next/dist/docs/` antes de cambiar estas opciones o escribir código del App Router, como exige AGENTS.md.

**Estilos:** Tailwind v4 mediante `@import "tailwindcss"` en `app/globals.css`. Los tokens del tema usan `@theme inline` y se mapean a las variables de fuente Geist definidas en `app/layout.tsx`.

**Alias de ruta:** `@/*` resuelve a la raíz del repositorio (`tsconfig.json`).

**Idioma:** el texto de la UI del producto está en español (ver `README.md` y el prototipo). Mantén los textos visibles para el usuario en español y el código y los comentarios en inglés, salvo que el usuario indique otra cosa.

**Flujo de trabajo:** `README.md` indica que el proyecto usa diseño dirigido por especificaciones (spec-driven design) con `/spec` y `/spec-impl`, del conjunto `Klerith/fernando-skills` (`npx skills@latest add Klerith/fernando-skills`). Esos comandos no están definidos en este repositorio.
