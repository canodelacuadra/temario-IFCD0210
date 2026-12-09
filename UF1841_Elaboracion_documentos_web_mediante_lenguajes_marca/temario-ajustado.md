# UF1841 — propuesta ajustada a 60 h

**15 sesiones × 4 h.** Propuesta práctica, no currículo oficial. Primer corte centrado en HTML; contrastar con los contenidos detallados de UF1841 y reservar otros lenguajes de marca si procede. CSS/JS no se asumen sin confirmar su encuadre. Cada sesión combina explicación, ejemplo, práctica y revisión. Entregables breves acumulables.

| Sesión | Horas acumuladas | Tema | Resultado / entrega |
|---|---:|---|---|
| 1 | 4 | Entorno, navegador, editor, estructura HTML mínima | Página válida + Git inicial |
| 2 | 8 | Encabezados, párrafos, listas, citas, énfasis | Documento con estructura clara |
| 3 | 12 | Enlaces, rutas absolutas/relativas, anclas, navegación | Pequeño sitio enlazado |
| 4 | 16 | Imágenes, `alt`, `figure`, multimedia básica, recursos | Página con recursos accesibles |
| 5 | 20 | Tablas: `caption`, `th`, `scope`, datos simples | Tabla accesible |
| 6 | 24 | Formularios I: `form`, `label`, `input`, `textarea`, botones | Formulario etiquetado |
| 7 | 28 | Formularios II: `select`, radio/checkbox, `fieldset`, `legend` | Formulario con grupos |
| 8 | 32 | Validación HTML y atributos (`required`, `type`, `pattern`, `autocomplete`) | Errores corregidos |
| 9 | 36 | Semántica: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer` | Página semántica |
| 10 | 40 | Metadatos, `title`, `lang`, `meta`, idioma, títulos, estructura reutilizable | Plantilla documentada |
| 11 | 44 | Validación automática/manual, accesibilidad básica, teclado, contraste | Informe + correcciones |
| 12 | 48 | Proyecto integrado: página o mini sitio acordado | Primera versión |
| 13 | 52 | Proyecto integrado: contenidos, recursos, revisión, accesibilidad | Versión mejorada |
| 14 | 56 | Git/GitHub: commits, `.gitignore`, README, revisión de cambios | Repositorio + historial |
| 15 | 60 | Repaso, prueba práctica, retroalimentación, siguientes pasos | Entrega + checklist |

## Ajuste de horas para debatir

- **HTML + estructura + metadatos + semántica:** 40 h (sesiones 1–10).
- **Validación + accesibilidad base:** 4 h.
- **Proyecto acumulativo:** 8 h.
- **Git/GitHub:** 4 h.
- **Repaso + evaluación:** 4 h; la evaluación puede integrarse también en el proyecto.
- **Contenidos no incluidos** (XML, XHTML, XSLT, CSS u otros): reasignar horas antes de usar; no son tiempo extra.

## Checklist para el hipotético alumno

1. Clona repo, abre `ejemplo/`, ejecuta `python -m http.server 8000`.
2. Encuentra página, navega enlaces, rellena formulario (no envía datos), lee tabla.
3. Revisa `lang`, `title`, jerarquía `h1`–`h6`, `alt`, labels, `caption`.
4. Valida HTML y navega con teclado.
5. Cambia texto/color contenido con Git diff; recupera un cambio con `git checkout` o `git restore`.
6. Entrega URL + README + commit, sin carpetas `node_modules` ni archivos temporales.
