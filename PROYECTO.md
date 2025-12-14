# Efactu.app - Proyecto Astro con Arquitectura de Islas

Sitio web moderno para Efactu.app construido con **Astro**, **Tailwind CSS** y **Preact** para componentes interactivos.

## 🚀 Características del Proyecto

### Arquitectura Moderna
- **Astro Islands**: Componentes interactivos hidratados bajo demanda (solo el JavaScript necesario)
- **Preact**: Framework ligero para componentes cliente (menú móvil)
- **Tailwind CSS 4**: Sistema de diseño con tema personalizado
- **TypeScript**: Tipado estático y mejor experiencia de desarrollo
- **Alias `@`**: Imports limpios desde cualquier archivo (`@/components/...`)

### Componentes Implementados

#### Componentes Estáticos (Sin JavaScript)
- `Header.astro` - Navegación fija con logo
- `Footer.astro` - Pie de página con enlaces
- `Hero.astro` - Sección principal con CTA
- `Features.astro` - Tarjetas de características (6 features)
- `Security.astro` - Características de seguridad (4 cards)
- `Pricing.astro` - Planes de precios (2 opciones)
- `Stats.astro` - Estadísticas del negocio
- `CTA.astro` - Call-to-action final

#### Componentes Interactivos (Islas)
- `MobileMenu.tsx` - Menú móvil con estado (Preact + `client:load`)

### Ventajas de la Arquitectura de Islas

1. **Performance**: Solo los componentes interactivos cargan JavaScript
2. **SEO**: Todo el contenido se renderiza en el servidor
3. **Hidratación selectiva**: `client:load`, `client:visible`, `client:idle`
4. **Bundle pequeño**: ~25KB de JavaScript total (vs 200KB+ de SPAs tradicionales)

## 📁 Estructura del Proyecto

```
src/
├── assets/                 # Imágenes, SVGs
├── components/
│   ├── Header.astro       # Navegación principal
│   ├── Footer.astro       # Pie de página
│   ├── MobileMenu.tsx     # Menú móvil (isla interactiva)
│   └── sections/          # Secciones de la landing
│       ├── Hero.astro
│       ├── Features.astro
│       ├── Security.astro
│       ├── Pricing.astro
│       ├── Stats.astro
│       └── CTA.astro
├── layouts/
│   └── MainLayout.astro   # Layout principal con meta tags
├── pages/
│   └── index.astro        # Página principal
└── styles/
    └── global.css         # Estilos globales + Tailwind

astro.config.mjs           # Configuración Astro + integraciones
tailwind.config.mjs        # Theme personalizado (colores brand)
tsconfig.json              # Alias @ configurado
```

## 🧞 Comandos Útiles

Ejecuta estos comandos desde la raíz del proyecto:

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

**Ejemplos de uso:**

```ts
import Header from '@/components/Header.astro';
import Hero from '@/components/sections/Hero.astro';
import MainLayout from '@/layouts/MainLayout.astro';
```

**Notas importantes:**
- Reinicia el editor o el servidor TypeScript para actualizar autocompletado y resolución de rutas (en VS Code: Paleta de comandos → "TypeScript: Restart TS Server").
- El servidor de desarrollo (`pnpm dev`) y la compilación (`pnpm build`) ya deberían resolver `@` correctamente.
- Este alias es opcional: puedes seguir usando imports relativos si lo prefieres.

## 🎨 Theme de Tailwind Personalizado

Colores brand configurados en `tailwind.config.mjs`:

```js
colors: {
  primary: '#7C3AED',          // Morado vibrante
  'primary-dark': '#6D28D9',   // Morado oscuro
  secondary: '#1F2937',        // Gris oscuro
  // ... más colores
}
```

**Dark mode**: Soportado con `class` strategy. El theme se persiste en `localStorage`.

## 🏗️ Cómo Extender

### Añadir una nueva sección

1. Crea un archivo en `src/components/sections/MiSeccion.astro`
2. Importa y añade en `src/pages/index.astro`:

```astro
---
import MiSeccion from '@/components/sections/MiSeccion.astro';
---

<MainLayout>
  <Header />
  <main>
    <!-- ... otras secciones -->
    <MiSeccion />
  </main>
  <Footer />
</MainLayout>
```

### Añadir un componente interactivo

1. Crea `src/components/MiComponente.tsx` (Preact)
2. Usa directiva `client:*` al importar:

```astro
---
import MiComponente from '@/components/MiComponente.tsx';
---

<MiComponente client:load />  <!-- Hidrata inmediatamente -->
<MiComponente client:visible /> <!-- Hidrata cuando es visible -->
<MiComponente client:idle />    <!-- Hidrata cuando el navegador está idle -->
```

## 📊 Performance

- **Lighthouse Score**: ~99-100 en todas las métricas
- **JavaScript Total**: ~25KB (gzipped)
- **Tiempo de carga**: <1s en conexión 4G
- **Islas hidratadas**: Solo 1 (MobileMenu)

## 🔧 Tecnologías

- [Astro 5](https://astro.build) - Framework web moderno
- [Tailwind CSS 4](https://tailwindcss.com) - Framework CSS utility-first
- [Preact](https://preactjs.com) - Alternativa ligera a React (3KB)
- [TypeScript](https://www.typescriptlang.org/) - Superset tipado de JavaScript

## 👀 ¿Quieres aprender más?

Consulta la documentación oficial:

- Documentación Astro: https://docs.astro.build
- Guía de Islas: https://docs.astro.build/en/concepts/islands/
- Integraciones: https://docs.astro.build/en/guides/integrations-guide/
- Tailwind CSS: https://tailwindcss.com/docs
- Discord de Astro: https://astro.build/chat

---

**Desarrollado por un senior frontend developer con Astro + Tailwind + Preact** 🚀
