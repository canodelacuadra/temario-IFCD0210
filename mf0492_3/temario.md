# MF0492_3 — Programación web en el entorno servidor

**Módulo:** 240 h · **Sesión:** 4 h 15 min · pausas incluidas.

**Certificado:** IFCD0210 · **Familia:** Informática y comunicaciones.

**Módulo autónomo:** MF0492_3 no presupone MF0491_3 ni conocimientos previos de programación, HTML, CSS o formularios; se parte de cero. [Volver al índice general](../README.md).

**Referencia:** BOE-A-2011-19503, Anexo VIII (ficha modificada por RD 628/2013). Contenidos históricos se adaptan a tecnología actual; objetivos se conservan.

**Stack orientativo:** Node.js + Express + SQLite + EJS para SSR, `fetch` + DOM para CSR y `express.static` para recursos estáticos. Enfoque en conceptos: el stack concreto puede sustituirse por otro equivalente (PHP, Java, Python) manteniendo los objetivos oficiales.

**Secuencia oficial:** UF1844 → UF1845 → UF1846. Para cursar UF1845 debe haberse superado UF1844; para cursar UF1846, UF1844 y UF1845.

## Punto de partida

- **Sin prerrequisitos didácticos:** UF1844 arranca con entorno de trabajo, terminal, Git, lógica de programación y JavaScript esencial antes de entrar en POO y desarrollo web.
- **Nivelación web y formularios:** HTML semántico, CSS básico, responsive y formularios HTML accesibles desde cero (etiquetas, tipos, restricciones, autocomplete, errores y teclado), para alumnado que no haya cursado MF0491_3.
- **SSR, CSR y recursos estáticos:** EJS para renderizar HTML en servidor, `fetch` + DOM nativo para renderizar en cliente, y `express.static` para CSS, JS, imágenes y recursos públicos; sin framework SPA obligatorio.
- **Formatos de intercambio:** JSON como formato principal para APIs y datos, YAML para configuración y OpenAPI, y XML esencial (bien formado/válido, DTD/XSD, XPath/XSLT básicos y seguridad XXE) para cubrir CE1.4–CE1.5.
- **Portfolio y despliegue progresivo:** prototipo estático en GitHub Pages y aplicación Express en Render, con URL documentada en el README; la implantación formal se reserva para MF0493_3.
- **Misma aplicación, tres pasos:** el proyecto de UF1844 crece con datos en UF1845 y con servicios distribuidos en UF1846.

## Unidades formativas

- [**UF1844** — Desarrollo de aplicaciones web en el entorno servidor · 90 h](uf1844.md)

  21 sesiones; contenido; práctica; producto; comprobación por sesión. Proyecto S18–S19; evaluación S20–S21.
- [**UF1845** — Acceso a datos en aplicaciones web del entorno servidor · 90 h](uf1845.md)

  21 sesiones; contenido; práctica; producto; comprobación por sesión. Proyecto S18–S19; evaluación S20–S21.
- [**UF1846** — Desarrollo de aplicaciones web distribuidas · 60 h](uf1846.md)

  14 sesiones; contenido; práctica; producto; comprobación por sesión. Proyecto S11–S12; evaluación S13–S14.

**Calendario aproximado:** 56 sesiones orientativas (21 + 21 + 14) = 238 h; resto hasta 240 h para ajustes. Mantener la secuencia UF1844 → UF1845 → UF1846.

**Total por UF:** UF1844 21 · UF1845 21 · UF1846 14.

## Sesiones

Cada sesión contiene:

- **Contenido:** lista de temas.
- **Práctica:** actividad aplicada.
- **Producto:** evidencia verificable.
- **Comprobación:** criterios mínimos.
- **Proyecto evolutivo:** UF1844 S18–S19 · UF1845 S18–S19 · UF1846 S11–S12; sesiones previas aportan contenidos. Una misma aplicación y repositorio crecen desde el servidor hasta el acceso a datos y los servicios distribuidos, y se despliegan progresivamente (GitHub Pages/Render) manteniendo versión local funcional.
- **Convocatoria1 + Convocatoria2 teórica/práctica por UF**; **dos últimas sesiones** por UF.
- Convocatoria2 si no se aprobó Convocatoria1: recuperación + profundización.
- Convocatoria2 si **todos** aprobaron Convocatoria1: **actividad complementaria**.
- Complementaria: reto integrador; ampliación; mejora documentada; clínica; demostración; auditoría; prueba con usuario.
- Convocatoria1 no incluye actividad complementaria.

## Despliegue progresivo y portfolio

Cada alumno construye un portfolio con repositorio, prototipo estático y aplicación desplegada. Es un despliegue ligero de portfolio, no la implantación formal del sistema.

### Plataformas

- **GitHub:** repositorio, commits, README con URL del prototipo y de la aplicación, instrucciones y limitaciones de despliegue.
- **GitHub Pages:** prototipo HTML/CSS/formulario de UF1844 S5; solo recursos estáticos, sin Express, SSR, sesiones ni BD.
- **Render:** aplicación Express real (SSR/CSR/API) desde UF1844 S18–S19, UF1845 S18–S19 y UF1846 S11–S12; despliegue desde GitHub, variables de entorno, logs y HTTPS. Verificar condiciones vigentes del plan gratuito (suspensión por inactividad, disco efímero).
- **Alternativas:** Railway, Fly.io o la plataforma del centro si ya está disponible. Cloudflare/Netlify se pueden usar para el prototipo estático; para la app Express/SQLite exigirían adaptación del stack y no son la opción principal.

### Hitos

- **UF1844 S5:** publicar el prototipo en GitHub Pages (rama `gh-pages` o carpeta `docs/`) y anotar la URL en el README; si no hay cuenta o remoto, documentar y publicar en cuanto sea posible.
- **UF1844 S17:** checklist de despliegue: `npm start`, `PORT` desde entorno, `.env.example`, ruta `/salud`, datos de ejemplo, README con URL e instrucciones.
- **UF1844 S18–S19:** desplegar V1 y V2 en Render, comprobar vistas EJS, CSR, formularios, sesiones y estáticos en la URL pública y documentar URL y limitaciones.
- **UF1845 S17–S19:** preparar despliegue con BD: scripts de creación/carga, datos sintéticos, variables de entorno, estrategia de seed/reinicio ante disco efímero (o BD gestionada/disco persistente si está disponible); redesplegar V1/V2 y verificar la demo pública.
- **UF1846 S10–S12:** variables de entorno para claves de servicios, fallback y ruta `/salud`; desplegar V1/V2, verificar API, consumo de servicios, autenticación y fallback en la URL pública; documentar URL final.

### Reglas y cautelas

- **Sin secretos en Git:** claves y configuración sensible como variables de entorno de la plataforma; `.env.example` en el repo.
- **Sin datos personales reales:** demo con datos sintéticos; limitar el alcance del entorno gratuito.
- **Siempre versión local funcional:** la plataforma es una evidencia de portfolio, no el único soporte; la disponibilidad de un servicio gratuito no condiciona la evaluación. Si la plataforma falla o limita el acceso, se adjuntan URL, capturas, logs o vídeo breve y demo local.
- **Límite con MF0493_3:** en MF0492_3 se hace despliegue ligero de portfolio (prototipo + app + URL + README). La implantación formal (entornos, servidores, dominios/TLS, seguridad de producción, backups/restauración, monitorización, empaquetado, scripts de instalación, CI/CD y documentación de implantación) se reserva para MF0493_3.

## Herramientas transversales

### VS Code

- Editor HTML/CSS/JS/JSON/YAML/SQL/XML/EJS/OpenAPI; autocompletado; extensiones; formato; lint; depuración; validadores HTML/CSS.
- Terminal integrado; VS Code + Git; cliente HTTP (REST Client, Thunder Client o similar); CLI de SQLite o cliente de BD; herramientas de desarrollo del navegador para inspeccionar DOM, red, formularios y consola.
- No exigir extensión concreta si el centro tiene herramienta propia.

### Git

- **UF1844 S1:** iniciar repo + `.gitignore` + README + commit.
- **Cada práctica:** commit pequeño + mensaje claro.
- Revisar `git status`, `git diff`, `git log`; `git add`, `git commit`, `git push`, `git restore`.
- Ramas sencillas si procede; no reescribir historial.
- No subir `node_modules`, temporales, `.env`, `.sqlite` con datos reales, volcados, contraseñas, tokens, claves ni datos personales.
- **Proyecto/evaluación:** repo limpio + instrucciones + commit + URL de prototipo/demo y limitaciones de despliegue documentadas.
- Git no sustituye contenidos de UF1844–UF1846 ni evaluación.

### IA

**Integrar como apoyo opcional**, siempre con comprobación. **No se aporta norma del centro; aplicarla si existe.**

Puede ayudar a:

- explicar conceptos + errores;
- proponer ejercicios + ejemplos + checklists;
- generar borradores de código, SQL, JSON/YAML, XML, EJS, OpenAPI o documentación para analizar;
- revisar estructura + manejo de errores + seguridad básica + tests + documentación;
- sugerir pruebas + casos límite;
- resumir documentación oficial;
- crear commits `draft`, no decidir si algo es correcto.

Requisitos:

- **Entender + ejecutar + validar + corregir lo entregado.**
- No copiar sin verificar sintaxis + funcionalidad + seguridad + accesibilidad + licencia.
- No inventar versiones + APIs + resultados + referencias.
- No introducir datos personales + reservados + contraseñas + cadenas de conexión + secretos + volcados reales.
- No usar IA para falsear evidencia + respuestas + documentación + evaluación.
- Confirmar normas del centro si existen; no suponer IA permitida o prohibida.

## Enfoque por conceptos y adaptación tecnológica

- **Stack orientativo:** Node.js + Express + SQLite + EJS para SSR, `fetch` + DOM para CSR y `express.static` para estáticos; alternativa equivalente si el centro lo exige. Los objetivos oficiales están por encima de la sintaxis concreta.
- **HTML/CSS y formularios:** nivelación desde cero orientada a vistas de servidor: HTML semántico, box model, Flexbox/Grid, responsive, contraste y foco; formularios accesibles con `label`, `fieldset`/`legend`, tipos de `input`, restricciones nativas, `autocomplete`, mensajes de error, teclado y validación en servidor obligatoria.
- **Recursos estáticos:** distinguir recurso estático servido directamente (`express.static('public')` en Express; `DocumentRoot`/`Alias` y `Options -Indexes` en Apache), HTML renderizado en servidor (SSR), JSON para CSR y ficheros privados descargados con control de acceso. `public/` para CSS, JS e imágenes públicas; subidas privadas fuera de `express.static`.
- **SSR con EJS:** el servidor genera HTML con plantillas (vistas, parciales, paso de datos, formularios con PRG, errores, CSRF y escapado). EJS es el vehículo para entender el SSR; conceptos extrapolables a Pug, Handlebars, Blade o Thymeleaf. Evitar `<%- %>` con datos no confiables.
- **CSR con `fetch` + DOM:** el cliente consume JSON y construye/actualiza la interfaz con APIs seguras del DOM, eventos, estados de carga/error/vacío, accesibilidad y gestión de foco. Sin framework SPA obligatorio; React/Vue se presentan como evolución.
- **SSR, CSR e híbrido:** comparar primera carga, SEO, interactividad, autenticación, complejidad y mantenimiento; una página SSR puede incluir una isla CSR y un formulario SSR puede mejorar progresivamente con `fetch`.
- **Componente servidor (servlet):** rutas, controladores, middleware y servicios HTTP; **componente cliente (applet):** componente web que consume la API; **servicios distribuidos:** REST/OpenAPI/JWT/OAuth como práctica actual y SOAP/WSDL/UDDI/WS-Security/SAML/XACML como comparativa conceptual.
- **POO:** clases, encapsulación, herencia, polimorfismo, composición, interfaces, excepciones; genéricos y sobrecarga de forma conceptual o con TypeScript si se decide; sin atarse a una biblioteca.
- **SQL estándar:** SQLite para prácticas sin instalación; adaptar sintaxis si se usa MySQL/PostgreSQL. El objetivo es el estándar SQL y el acceso desde servidor, no un producto concreto.
- **JSON y YAML:** formatos protagonistas de intercambio y configuración; JSON para APIs, payloads y datos, con serialización, errores y JSON Schema; YAML para configuración y OpenAPI, con indentación, parseo seguro, valores por defecto y conversión JSON ↔ YAML.
- **XML esencial:** lenguaje estándar de marcas extendido para CE1.4–CE1.5; estructura, bien formado frente a válido, namespaces, DTD/XSD, XPath/XSLT básicos, panorama de estándares XML (XHTML, XQuery, XAdES, XML-Encryption), parser seguro frente a XXE y criterio de elección frente a JSON/YAML.
- **Proyecto evolutivo:** misma aplicación/repositorio en las tres UFs; los conceptos se reaprovechan y se documentan.
- **Seguridad y licencias:** validar entradas, consultas preparadas, contraseñas con hash, secretos fuera de Git, cookies seguras, mínimo privilegio, dependencias con licencia compatible y sin datos personales reales; no exponer `.env`, `node_modules`, `src`, BD ni `uploads/` privados desde `public/`.

## Fusión si hay solapes

- UF1844 sugeridas: S9 + S17 (errores/pruebas/calidad y documentación/integración).
- UF1845 sugeridas: S12 + S13 (JSON/YAML y XML esencial) o S8 + S9 (SQL V y estructuras alternativas).
- UF1846 sugeridas: S5 + S6 (seguridad en servicios).
- Conservar siempre **dos evaluaciones finales por UF** + condición de actividad complementaria.
- Si sobran sesiones: profundizar proyecto + pruebas + seguridad + documentación + integración.
- Contenidos obsoletos se omiten; objetivos equivalentes se cubren con Node.js/Express/EJS/`fetch`/estáticos + HTML/CSS/formularios + POO + SQL + JSON/YAML/XML + REST + seguridad + documentación.
