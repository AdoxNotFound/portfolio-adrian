# Documentación del proyecto

Esta carpeta tiene lo técnico del sitio. La documentación personal (CV, LinkedIn, inventario laboral, búsqueda de empleo) vive en un repo **privado** aparte, porque tiene datos personales (fecha de nacimiento, montos de contratos, detalles de confidencialidad) que no deben estar en un repo público.

## Contenido

- [`deployment.md`](./deployment.md) — Cómo está desplegado el sitio y el stack técnico.

## Repos relacionados (privados)

Este proyecto **depende de** [plan-carrera-adrian](https://github.com/AdoxNotFound/plan-carrera-adrian) para la documentación personal — ahí es donde se actualizan CV, LinkedIn, inventario laboral y búsqueda de empleo, no acá.

- **[plan-carrera-adrian](https://github.com/AdoxNotFound/plan-carrera-adrian)** (privado) — CV maestro, borrador de LinkedIn, inventario laboral y búsqueda curada de empleo. Repo vivo: se sigue actualizando ahí.
- **[job-application-tracker](https://github.com/AdoxNotFound/job-application-tracker)** (privado) — Kanban de seguimiento de postulaciones (Next.js + MongoDB + auth). También depende de `plan-carrera-adrian` para el contexto de qué oportunidades trackear.

## Nota

Este repo (`portfolio-adrian`) es público porque muestra el código del sitio. Los repos de arriba son privados porque tienen información personal. Si en algún momento se agrega contenido a `docs/` acá, primero confirmar que no tenga datos personales antes de commitear.
