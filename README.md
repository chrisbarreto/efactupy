# Astro Starter Kit: Basics

```sh
pnpm create astro@latest -- --template basics
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
│   └── favicon.svg
├── src
│   ├── assets
│   │   └── astro.svg
````markdown
# Inicio rápido — Astro (Plantilla: Basics)

```sh
pnpm create astro@latest -- --template basics
```

> 🧑‍🚀 ¿Desarrollador experimentado? Puedes borrar este archivo si lo deseas.

## 🚀 Estructura del proyecto

Dentro de este proyecto Astro verás las siguientes carpetas y archivos principales:

```text
/
├── public/
│   └── favicon.svg
├── src
│   ├── assets
│   │   └── astro.svg
│   ├── components
│   │   └── Welcome.astro
│   ├── layouts
│   │   └── Layout.astro
│   └── pages
│       └── index.astro
└── package.json
```

Para más detalles sobre la estructura de un proyecto Astro, consulta la guía oficial: https://docs.astro.build/en/basics/project-structure/

## 🧞 Comandos útiles

Ejecuta estos comandos desde la raíz del proyecto en un terminal:

| Comando                   | Acción                                              |
| :------------------------ | :-------------------------------------------------- |
| `pnpm install`            | Instala las dependencias                            |
| `pnpm dev`                | Inicia el servidor de desarrollo en `localhost:4321`|
| `pnpm build`              | Compila el sitio para producción en `./dist/`       |
| `pnpm preview`            | Previsualiza la compilación localmente              |
| `pnpm astro ...`          | Ejecuta comandos del CLI de Astro (ej. `astro check`)|
| `pnpm astro -- --help`    | Muestra ayuda del CLI de Astro                      |

## 🧭 Uso del alias de import `@`

Este proyecto configura un alias conveniente para importar desde `src/` usando `@`.

- Soporte en TypeScript/IDE: definido en `tsconfig.json` mediante `compilerOptions.paths`:

	- `"@/*": ["src/*"]`
	- `"@": ["src"]`

- Runtime / build: Vite está configurado en `astro.config.mjs` con un alias para que el servidor de desarrollo y la compilación resuelvan `@` hacia la carpeta `src`.

Ejemplos de uso:

```ts
import Header from '@/components/Header.astro';
import { formatDate } from '@/lib/date';
```

Notas importantes:

- Reinicia el editor o el servidor TypeScript para actualizar autocompletado y resolución de rutas (en VS Code: Paleta de comandos → "TypeScript: Restart TS Server").
- El servidor de desarrollo (`pnpm dev`) y la compilación (`pnpm build`) ya deberían resolver `@` correctamente.
- Este alias es opcional: puedes seguir usando imports relativos si lo prefieres.

## 👀 ¿Quieres aprender más?

Consulta la documentación oficial de Astro o únete al canal de Discord:

- Documentación: https://docs.astro.build
- Discord: https://astro.build/chat

````
- The dev server (`pnpm dev`) and production build (`pnpm build`) should already resolve `@` correctly.
- If you prefer relative imports, you don't have to change existing files; this alias is opt-in.

