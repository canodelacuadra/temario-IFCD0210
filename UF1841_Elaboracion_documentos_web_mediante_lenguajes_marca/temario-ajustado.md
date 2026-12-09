# UF1841 — propuesta ajustada a 60 h

**15 sesiones; 60 h lectivas.** Si cada jornada dura 4 h + 15 min, los 15 min son pausa. Interpretación pendiente de confirmar. Propuesta práctica, no currículo oficial. Primer corte centrado en HTML; contrastar con los contenidos detallados de UF1841. CSS/JS no se asumen sin confirmar su encuadre. Cada sesión combina explicación, ejemplo, práctica y revisión. Entregables breves acumulables. **UF1843 cubre usabilidad y accesibilidad.**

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
| 11 | 44 | Validación automática/manual y revisión de marcado | Informe + correcciones |
| 12 | 48 | Proyecto integrado: página o mini sitio acordado + Git inicial | Primera versión |
| 13 | 52 | Proyecto integrado: contenidos, recursos, revisión + commits/`.gitignore`/README | Versión mejorada + repositorio |
| 14 | 56 | **Evaluación impuesta por el centro — Convocatoria 1** | Prueba/entrega Convocatoria 1 |
| 15 | 60 | **Evaluación impuesta por el centro — Convocatoria 2**; si todos aprueban Convocatoria 1, actividad complementaria | Convocatoria 2 **o** actividad complementaria |

### Actividad complementaria para S15 (si todos aprueban Convocatoria 1)

Propuesta, sujeta a instrucciones del centro: **reto integrador adicional, profundización o ampliación, revisión/mejora del proyecto o clínica de resolución de problemas**. No sustituye la reserva de Convocatoria 2 para quien no haya aprobado Convocatoria 1.

## Ajuste de horas para debatir

- **HTML + estructura + metadatos + semántica:** 40 h (sesiones 1–10).
- **Validación + revisión de marcado:** 4 h.
- **Proyecto acumulativo + Git/GitHub:** 8 h.
- **Evaluación Convocatoria 1 + Convocatoria 2:** 8 h.
- **Usabilidad + accesibilidad:** UF1843, no UF1841.
- **Contenidos no incluidos** (XML, XHTML, XSLT, CSS u otros): reasignar horas antes de usar; no son tiempo extra.

## Checklist para el hipotético alumno

1. Clona repo, abre `ejemplo/`, ejecuta `python -m http.server 8000`.
2. Encuentra página, navega enlaces, rellena formulario (no envía datos), lee tabla.
3. Revisa `lang`, `title`, jerarquía `h1`–`h6`, `alt`, labels, `caption`.
4. Valida HTML; revisa accesibilidad en profundidad en UF1843.
5. Cambia texto/color contenido con Git diff; recupera un cambio con `git checkout` o `git restore`.
6. Entrega URL + README + commit, sin carpetas `node_modules` ni archivos temporales.
