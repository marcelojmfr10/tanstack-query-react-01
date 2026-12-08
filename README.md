# 01-crypto-random

Introducción a TanStack Query frente a `useEffect`.

## Stack

- React 19.1.1
- Vite 7.1.7
- TypeScript 5.8.3
- TanStack Query 5.90.2

## Arquitectura

- Comparación de manejo de carga/error/refetch.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/AppClassic.tsx` | Versión sin librería |
| `src/App.tsx · AppQuery.tsx` | Versión con Query |
| `src/hooks/` | Hook de número aleatorio |

## Puesta en marcha

```bash
yarn install
yarn dev
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `yarn dev` | `vite` |
| `yarn build` | `tsc -b && vite build` |
| `yarn lint` | `eslint .` |
| `yarn preview` | `vite preview` |
