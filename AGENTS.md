# AGENTS.md — 01-crypto-random

Introducción a TanStack Query frente a `useEffect`.

## Stack

- React 19.1.1
- Vite 7.1.7
- TypeScript 5.8.3
- TanStack Query 5.90.2

## Comandos

Gestor de paquetes: `yarn`.

| Comando | Ejecuta |
|---|---|
| `yarn dev` | `vite` |
| `yarn build` | `tsc -b && vite build` |
| `yarn lint` | `eslint .` |
| `yarn preview` | `vite preview` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/AppClassic.tsx` | Versión sin librería |
| `src/App.tsx · AppQuery.tsx` | Versión con Query |
| `src/hooks/` | Hook de número aleatorio |

## Arquitectura

- Comparación de manejo de carga/error/refetch.

## Convenciones

- Queries en hooks.

Más detalle en [README.md](./README.md).
