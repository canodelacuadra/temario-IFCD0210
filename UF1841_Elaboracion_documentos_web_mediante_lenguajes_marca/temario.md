# UF1841 — Elaboración de documentos web mediante lenguajes de marcas

- **Certificado:** IFCD0210 — Desarrollo de aplicaciones con tecnologías web
- **Módulo:** MF0491_3 — Programación web en el entorno cliente
- **Unidad formativa:** UF1841
- **Duración:** 60 horas
- **Sesiones:** 255 minutos; pausas incluidas
- **Referencia:** BOE-A-2011-19503, Anexo VIII. Contenidos históricos se adaptan a tecnologías actuales sin reducir objetivos.

## Calendario

- Seguir el reparto real del centro; no forzar 15 sesiones iguales.
- Patrón orientativo: **14 sesiones completas + una sesión breve**; la Convocatoria 2 puede ocupar el resto.
- Convocatoria 1: penúltima sesión. Convocatoria 2: última sesión, posiblemente breve.
- Las **dos últimas sesiones** están reservadas para evaluación teórica y práctica.
- Total: **60 horas**; sesiones de **4 h 15 min**.

## Qué vas a aprender

### 1. Diseño y estructura web

- Principios de diseño; objetivos y usuarios; contenidos; composición; navegación.
- Estructura de sitio y página; enlazabilidad; compatibilidad con navegadores.
- Presentación en pantalla, móvil, dispositivos específicos e impresión.
- Separar contenido, estructura y estilo; accesibilidad y usabilidad básicas.
- Editor, inspección en navegador, validación, documentación, Git y GitHub.

### 2. Lenguajes de marcas

- Sintaxis: marcas, elementos, atributos, comentarios, caracteres especiales y codificación.
- Estructura general; metadatos e instrucciones de proceso; documentos válidos y bien formados.
- Esquemas; relación entre SGML, XML, XHTML y HTML; historia y versiones.
- XML: documentos, espacios, esquemas y procesamiento básico; XHTML como versión XML de HTML.
- HTML moderno: `!doctype`, `html`, `head`, `body`, `meta`, `title`, `lang`, `link`, `script`.
- Semántica: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `figure`, `details`.
- Encabezados, párrafos, texto, énfasis, listas, enlaces, tablas, formularios, contenido incrustado.
- Elementos obsoletos (`font`, `center`, `blink`, `marquee`, `frameset`, etc.): qué se reemplaza y por qué.
- Marcas internas de documentación; metadatos; atributos `data-*`, `aria-*`, `role` cuando proceda.

### 3. Enlaces, imágenes, multimedia y contenido incrustado

- URLs; rutas absolutas/relativas; fragmentos internos; correo; descarga; destino; `title`; `accesskey`.
- Navegación; imágenes enlazadas; enlaces externos; verificación de destinos.
- Imágenes: formatos; tamaño; `alt`; `figure`; `figcaption`; `picture`; `srcset`; `sizes`; SVG.
- Imágenes de fondo; imágenes estáticas y dinámicas; contenido decorativo vs informativo.
- Audio y vídeo: formatos; `controls`; `poster`; `track`; subtítulos; transcripciones; accesibilidad.
- Mapas interactivos accesibles; `<map>`/`<area>`; alternativas modernas y responsive.
- `<iframe>`; contenido relacionado; componentes embebidos; restricciones y seguridad básicas.
- `<canvas>`, `<svg>`, animación y `<dialog>`; inserción de `script`, controles cliente y componentes.
- Efectos especiales accesibles: CSS transitions/animations; `prefers-reduced-motion`; efectos nativos.
- **Programar comportamientos** corresponde a UF1842; UF1841 cubre inserción e integración.

### 4. Formularios

- Finalidad y procesamiento; métodos; URL de acción; nombres y valores.
- `form`, `label`, `input`, `textarea`, `select`, `option`, `optgroup`, `button`, `datalist`.
- `fieldset`, `legend`, `output`; grupos; checkbox; radio; botones; otros controles.
- Tipos modernos (`email`, `url`, `tel`, `number`, `date`, `time`, `search`, `color`, `range`, `file`).
- `placeholder`; `required`; `min`; `max`; `step`; `pattern`; `minlength`; `maxlength`; `multiple`.
- `autocomplete`; `name`; `id`; `for`; dispositivos móviles; teclado; orden de edición; foco.
- Validación HTML incorporada + validación adicional; mensajes; accesibilidad; no depender solo del color.
- Formateado con CSS; accesibilidad; no enviar datos en ejercicios salvo backend previsto.

### 5. Tablas y listas

- Listas ordenadas, desordenadas, definición y anidadas; formato con CSS.
- `table`, `caption`, `thead`, `tbody`, `tfoot`, `tr`, `th`, `td`, `col`, `colgroup`.
- `scope`; `headers`; `id`; agrupación de filas/columnas; tablas anidadas.
- Celdas; contenido; alineación; tamaño; bordes con CSS; buenas prácticas.
- Tablas para datos, no para maquetación; accesibilidad; ejemplos responsive sin ocultar información.

### 6. Hojas de estilo web

- CSS: sintaxis; reglas; propiedades; valores; comentarios; unidades; colores; variables.
- Selectores básicos y combinadores; pseudoclases; pseudoelementos; especificidad; orden.
- Herencia; cascada; estilos en línea, incrustados y externos; `@import`; reset/normalize.
- Tipografía; color; fondo; imágenes de fondo; espaciado; alineación; listas; enlaces; tablas; formularios.
- Box model; `box-sizing`; márgenes; relleno; bordes; dimensiones; `overflow`.
- Layout: flujo; `position`; `float`; `display`; Flexbox; Grid; responsive.
- `@media`; `@supports`; breakpoints; viewport; unidades responsive; imágenes responsive.
- Impresión; `@page`; `@media print`; visibilidad; legibilidad.
- Estilos estáticos y dinámicos; `@keyframes`; transiciones; animaciones; `prefers-reduced-motion`.
- Buenas prácticas; organización; reutilización; compatibilidad; accesibilidad; rendimiento básico.

### 7. Accesibilidad, usabilidad, calidad e integración

- Accesibilidad perceptible, operable, comprensible y robusta; criterios WCAG; normativa y estándares.
- `alt`; contraste; jerarquía; idioma; título; estructura; enlaces claros; foco; teclado; formularios.
- Multimedia accesible; responsive; reducción de movimiento; no obligar a usar un dispositivo concreto.
- Usabilidad; objetivos; interacción; navegación; orientación; composición; pruebas; retroalimentación.
- **UF1843 profundiza en accesibilidad y usabilidad; UF1841 incluye la base.**
- Validación automática + revisión manual; navegadores; móvil; lectores de pantalla; herramientas.
- Componentes reutilizables; selección; integración; conflictos; dependencias; licencias.
- Reconocer técnicas/herramientas de desarrollo; mejorar integración en el sistema.
- Verificar contenido, estilos, enlaces, recursos, formularios, multimedia y funcionalidades.
- Documentación interna y entrega; nombres; estructura; `.gitignore`; README; historial; commits.

## Objetivos oficiales

**C1:** Elaborar documentos utilizando lenguajes de marcas y estándares de desarrollo software.

- **CE1.1** Determinar las partes de un documento.
- **CE1.2** Reconocer técnicas de desarrollo; integración en el sistema; documentación según diseño.
- **CE1.3** Usar marcas adecuadas para documentación interna.
- **CE1.4** Realizar documentos con marcas para permitir interacción con usuario:
  - atributos de texto; color/imagen de fondo;
  - tablas y listas; enlaces a otros documentos;
  - imágenes estáticas/dinámicas; sonido; vídeo; imágenes de fondo;
  - marcos; ejecución de programas; controles cliente;
  - formularios para recoger y validar información;
  - mapas interactivos accesibles; efectos especiales.
- **CE1.5** Conocer características generales de hojas de estilo.
- **CE1.6** Aplicar estilos a documentos.
- **CE1.7** Construir documentos para dispositivos móviles y accesibilidad específica.

## Proyecto acumulativo

Mini sitio/página con estructura semántica, HTML válido, CSS responsive, navegación, enlaces,
recursos, imágenes accesibles, formulario, tabla/listas, componentes básicos, accesibilidad,
documentación, `.gitignore`, README, commits y verificación en navegador/mobile.

## Evaluación

### Convocatoria 1 — evaluación teórica y práctica

Comprobación de conocimientos + realización de prácticas sobre objetivos C1/CE1.1–CE1.7,
HTML/XHTML, XML, CSS, multimedia, formularios, accesibilidad, usabilidad y validación.

### Convocatoria 2 — evaluación teórica y práctica

Recuperación + profundización para quien no supere Convocatoria 1.

### Actividad complementaria en Convocatoria 2

Si todos han aprobado Convocatoria 1, sesión disponible para uno de:

- reto integrador; profundización o ampliación;
- mejora documentada del proyecto; revisión de calidad;
- clínica de resolución de problemas; demostración.

No sustituye Convocatoria 2 para quien no aprobó Convocatoria 1.

## Recursos

- BOE-A-2011-19503 / Real Decreto 1531/2011 + Real Decreto 628/2013.
- MDN Web Docs; HTML Living Standard; W3C; CSS; WCAG; validadores HTML/CSS/accesibilidad.
- Repositorios recomendados con: URL; qué enseña; nivel; módulo; licencia; forma de clonar/descargar;
  fecha de revisión; posible adaptación. No usar componentes sin comprobar licencia y accesibilidad.
