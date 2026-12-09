# Despliegue y stack técnico

## Repositorio y hosting

- Código: [github.com/AdoxNotFound/portfolio-adrian](https://github.com/AdoxNotFound/portfolio-adrian) (cuenta personal, pública)
- Producción: [portfolio-adrian-theta.vercel.app](https://portfolio-adrian-theta.vercel.app/)
- Deploy automático: Vercel está conectado al repo de GitHub — cada push a `main` dispara un build y deploy nuevo, no hace falta hacer nada manual en Vercel.
- Dominio: por ahora el subdominio gratuito de Vercel. Se puede conectar un dominio propio más adelante sin tener que rehacer nada del proyecto.

## Stack

- **Next.js 16** (App Router, Cache Components activado) — `src/app/`
- **TypeScript**
- **Tailwind CSS v4**
- **pnpm** como gestor de paquetes (se migró de npm a pnpm al principio del proyecto)

### Nota sobre pnpm

`pnpm-workspace.yaml` tiene `onlyBuiltDependencies: [unrs-resolver]` con `allowBuilds.unrs-resolver: true`. Esto es necesario porque pnpm bloquea por defecto los scripts de postinstall de esa dependencia (error `ERR_PNPM_IGNORED_BUILDS`); sin esa configuración, `pnpm install` falla.

## Estructura de contenido

Todo el texto del sitio (hero, proyectos, skills, educación, contacto) vive en dos archivos de datos, no está hardcodeado en los componentes:

- `src/data/profile.ts`: datos que no cambian por idioma (nombre, email, links a perfiles).
- `src/data/content.ts`: todo el contenido bilingüe (`es`/`en`), incluida la descripción de cada proyecto.

Para editar cualquier texto del sitio, se edita ahí — nunca directamente en los componentes de `src/components/`.

## Idioma (ES/EN)

El sitio tiene un toggle de idioma (botón en el header), no routing por idioma (no hay `/es` ni `/en` en la URL). La implementación:

- `src/i18n/LanguageProvider.tsx`: contexto de React que guarda el idioma elegido en `localStorage` y lo aplica al `<html lang="...">`.
- Por defecto arranca en español; el toggle cambia a inglés y se recuerda en el navegador del visitante.

## Favicon

`src/app/icon.svg` — un ícono propio con las iniciales "A10C" (el juego de palabras familiar con "Diez" = 10, el mismo patrón que el email `adrian10cr@proton.me`). Reemplaza al favicon genérico que trae `create-next-app` por defecto.

## Desarrollo local

```bash
pnpm install
pnpm dev        # http://localhost:3000
pnpm run lint
pnpm run build  # correr esto antes de cada push, para confirmar que no rompe nada
```

## Archivos que no son parte del proyecto

- `AGENTS.md` en la raíz: lo genera `create-next-app`/Next.js automáticamente, no fue escrito a mano. No se tocó su contenido.
- `.atl/`: caché local de una herramienta/skill, no tiene nada que ver con el sitio — está en `.gitignore`.
