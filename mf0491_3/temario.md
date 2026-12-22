# MF0491_3 — Programación web en el entorno cliente

**Módulo:** 180 h · **Sesión:** 4 h 15 min · pausas incluidas.

**Certificado:** IFCD0210 · **Familia:** Informática y comunicaciones.

**Módulo autónomo:** MF0491_3 no presupone conocimientos de MF0492_3; se parte de cero. [Volver al índice general](../README.md).

**Referencia:** BOE-A-2011-19503, Anexo VIII. Contenidos históricos se adaptan a tecnología actual; objetivos se conservan.

## Unidades formativas

- [**UF1841** — Elaboración de documentos web mediante lenguajes de marcas · 60 h](uf1841.md)

  14 + resto; contenido; práctica; producto; comprobación por sesión.
- [**UF1842** — Desarrollo y reutilización de componentes software y multimedia mediante lenguajes de guión · 90 h](uf1842.md)

  21 + resto; contenido; práctica; producto; comprobación por sesión.
- [**UF1843** — Aplicación de técnicas de usabilidad y accesibilidad en el entorno cliente · 30 h](uf1843.md)

  7 + resto; contenido; práctica; producto; comprobación por sesión.

**Calendario aproximado:** 42 + resto sesiones; ajustar solapes. Evaluación por UF en cada unidad formativa.

**Total por UF:** UF1841 14 + resto · UF1842 21 + resto · UF1843 7 + resto.

## Sesiones

Cada sesión contiene:

- **Contenido:** lista de temas.
- **Práctica:** actividad aplicada.
- **Producto:** evidencia verificable.
- **Comprobación:** criterios mínimos.
- **Proyecto:** UF1841 S11–S12 · UF1842 S18–S19 · UF1843 S5 + evaluación; sesiones previas aportan contenidos.
- **Publicación:** portfolio estático único en GitHub Pages (carpetas `uf1841/`, `uf1842/`, `uf1843/` y portada); Netlify como alternativa opcional.
- **Convocatoria1 + Convocatoria2 teórica/práctica por UF**; **dos últimas sesiones** por UF.
- Convocatoria2 si no se aprobó Convocatoria1: recuperación + profundización.
- Convocatoria2 si **todos** aprobaron Convocatoria1: **actividad complementaria**.
- Complementaria: reto integrador; ampliación; mejora documentada; clínica; demostración; auditoría; prueba con usuario.
- Convocatoria1 no incluye actividad complementaria.

## Publicación y portfolio

Los proyectos de las tres UF se publican en un **portfolio estático y permanente** en GitHub Pages. El proyecto integrado deja de ser solo local: tiene URL pública, portada, README con enlaces y evidencia de funcionamiento.

### Repositorio portfolio único (recomendado)

```text
portfolio-mf0491/
  index.html            portada con enlaces a UF1841, UF1842 y UF1843
  README.md             URL publicada, descripción, checklist y aprendizajes
  uf1841/index.html     proyecto UF1841
  uf1842/index.html     proyecto UF1842
  uf1843/index.html     proyecto accesible final
  assets/...            recursos compartidos si procede
```

- Publicar con GitHub Pages desde la rama `main` (raíz del repo o carpeta `/docs`).
- Cada proyecto en su carpeta con `index.html` propio y rutas **relativas** (CSS, JS, imágenes, enlaces) para que funcione bajo `https://usuario.github.io/portfolio/uf1841/`.
- Alternativa válida: un repositorio por UF y una portada de portfolio que enlace las tres URL. El repo único queda más ordenado y fácil de presentar.
- **Plataforma principal: GitHub Pages**. MF0491_3 es HTML, CSS y JavaScript de cliente: no necesita servidor, BD ni sesiones. Usa el mismo repositorio Git, no exige cuentas adicionales y deja URL permanente.
- **Netlify como alternativa opcional**: despliegue desde Git (con previews por rama) o arrastrando la carpeta del proyecto; útil si el centro lo usa, si Pages no está disponible o para comparar plataformas. No es obligatorio desplegar en ambas.

### Hitos por UF

- **UF1841 S11–S12:** publicar V1 en S11 y V2 en S12 dentro de `uf1841/`; comprobar rutas relativas de CSS/imágenes, enlaces, 404, móvil y accesibilidad básica; URL en README, enlace desde la portada y tag `entrega-uf1841`.
- **UF1842 S18–S19:** publicar V1 en S18 y V2 en S19 dentro de `uf1842/`; comprobar `fetch` con API pública con CORS o datos mock/locales, **sin secretos ni backend**, rutas de módulos JS/estáticos, consola, interacción, multimedia y accesibilidad; URL en README, enlace desde la portada y tag `entrega-uf1842`.
- **UF1843 S3–S5:** auditar las URL publicadas de UF1841/UF1842 (o un sitio de muestra si no existen) y publicar la versión accesible final en `uf1843/`; verificar la URL con Lighthouse/axe y teclado, documentar correcciones y retest; URL en README, enlace desde la portada y tag `entrega-uf1843`.
- **Cierre del módulo:** portada `index.html` con los tres proyectos, descripción breve y curso; README con las tres URL, evidencias y aprendizajes; repo limpio y etiquetado.

### Reglas y cautelas

- Publicar los **hitos/proyectos finales** de cada UF, no todos los ejercicios de práctica.
- Usar alias/usuario y datos ficticios: **sin nombres ni datos personales reales**. Si el alumnado es menor o el centro lo requiere, confirmar autorización y usar la organización/GitHub Classroom del centro.
- **Sin secretos en el repo:** nada de claves, tokens, contraseñas ni `.env`. En cliente, `fetch` solo a APIs públicas con CORS o a datos mock/locales; no depender de backend ni de rutas locales `file://`.
- Solo contenido estático: no prometer sesiones, servidor ni BD en este módulo.
- Si no hay cuenta/remoto o falla la red o la plataforma: mantener entrega local, documentar URL pendiente, capturas/evidencia y publicar en cuanto sea posible. La disponibilidad de GitHub Pages/Netlify **no condiciona la evaluación** de los CE; Netlify, un repositorio de la organización o el servicio del centro son alternativas válidas.
- Conservar copia local del portfolio y no reescribir el historial publicado; usar commits y tags de entrega.

## Herramientas transversales

### VS Code

- Editor HTML/CSS/JS; autocompletado; extensiones; validación; formato.
- Terminal integrado; VS Code + Git; inspección; Live Server u otro servidor local; publicación en GitHub Pages y DevTools/validadores.
- No exigir extensión concreta si el centro tiene herramienta propia.

### Git

- **S1 UF1841:** iniciar repo + `.gitignore` + README + commit.
- **Cada práctica:** commit pequeño + mensaje claro.
- Revisar `git status`, `git diff`, `git log`; `git add`, `git commit`, `git push`, `git restore`.
- Ramas sencillas si procede; no reescribir historial.
- No subir `node_modules`, temporales, `.env`, contraseñas, claves/tokens ni datos personales reales.
- **Proyecto/evaluación:** repo limpio + instrucciones + commit + URL de la carpeta de UF y portada del portfolio + tags de entrega.
- Publicar en GitHub Pages (Netlify opcional como alternativa); no reescribir historial ya publicado y mantener copia local.
- Git no sustituye contenidos de UF1841–UF1843 ni evaluación.

### IA

**Integrar como apoyo opcional**, siempre con comprobación. **No se aporta norma del centro; aplicarla si existe.**

Puede ayudar a:

- explicar conceptos + errores;
- proponer ejercicios + ejemplos + checklists;
- generar borradores HTML/CSS/JS para analizar;
- revisar estructura + accesibilidad + tests + documentación;
- sugerir pruebas + casos límite;
- resumir documentación oficial;
- crear commits `draft`, no decidir si algo es correcto.

Requisitos:

- **Entender + ejecutar + validar + corregir lo entregado.**
- No copiar sin verificar sintaxis + funcionalidad + accesibilidad + licencia.
- No inventar versiones + APIs + resultados + referencias.
- No introducir datos personales + reservados + contraseñas.
- No usar IA para falsear evidencia + respuestas + documentación + evaluación.
- Confirmar normas del centro si existen; no suponer IA permitida o prohibida.

## Fusión si hay solapes

- UF1841 sugeridas: S10 + S11.
- UF1842 sugeridas: S16 + S17.
- UF1843 sugeridas: S3 + S4.
- Conservar siempre **dos evaluaciones finales por UF** + condición de actividad complementaria.
- Si sobran sesiones: profundizar proyecto + testing + accesibilidad + componentes + multimedia + documentación.
- Contenidos obsoletos se omiten; objetivos equivalentes se cubren con HTML/CSS/JS modernos + componentes + accesibilidad.
