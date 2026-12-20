# MF0492_3 — Programación web en el entorno servidor

**Módulo:** 240 h · **Sesión:** 4 h 15 min · pausas incluidas.

**Certificado:** IFCD0210 · **Familia:** Informática y comunicaciones.

**Módulo autónomo:** MF0492_3 no presupone MF0491_3 ni conocimientos previos de programación; se parte de cero. [Volver al índice general](../README.md).

**Referencia:** BOE-A-2011-19503, Anexo VIII (ficha modificada por RD 628/2013). Contenidos históricos se adaptan a tecnología actual; objetivos se conservan.

**Stack orientativo:** Node.js + Express + SQLite + EJS para SSR y `fetch` + DOM para CSR. Enfoque en conceptos: el stack concreto puede sustituirse por otro equivalente (PHP, Java, Python) manteniendo los objetivos oficiales.

**Secuencia oficial:** UF1844 → UF1845 → UF1846. Para cursar UF1845 debe haberse superado UF1844; para cursar UF1846, UF1844 y UF1845.

## Punto de partida

- **Sin prerrequisitos didácticos:** UF1844 arranca con entorno de trabajo, terminal, Git, lógica de programación y JavaScript esencial antes de entrar en POO y desarrollo web.
- **SSR y CSR desde los fundamentos:** EJS para renderizar HTML en servidor y `fetch` + DOM nativo para renderizar en cliente; sin framework SPA obligatorio.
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
- **Proyecto evolutivo:** UF1844 S18–S19 · UF1845 S18–S19 · UF1846 S11–S12; sesiones previas aportan contenidos. Una misma aplicación y repositorio crecen desde el servidor hasta el acceso a datos y los servicios distribuidos.
- **Convocatoria1 + Convocatoria2 teórica/práctica por UF**; **dos últimas sesiones** por UF.
- Convocatoria2 si no se aprobó Convocatoria1: recuperación + profundización.
- Convocatoria2 si **todos** aprobaron Convocatoria1: **actividad complementaria**.
- Complementaria: reto integrador; ampliación; mejora documentada; clínica; demostración; auditoría; prueba con usuario.
- Convocatoria1 no incluye actividad complementaria.

## Herramientas transversales

### VS Code

- Editor JS/JSON/SQL/XML/EJS/OpenAPI; autocompletado; extensiones; formato; lint; depuración.
- Terminal integrado; VS Code + Git; cliente HTTP (REST Client, Thunder Client o similar); CLI de SQLite o cliente de BD; herramientas de desarrollo del navegador para inspeccionar DOM, red y consola.
- No exigir extensión concreta si el centro tiene herramienta propia.

### Git

- **UF1844 S1:** iniciar repo + `.gitignore` + README + commit.
- **Cada práctica:** commit pequeño + mensaje claro.
- Revisar `git status`, `git diff`, `git log`; `git add`, `git commit`, `git push`, `git restore`.
- Ramas sencillas si procede; no reescribir historial.
- No subir `node_modules`, temporales, `.env`, `.sqlite` con datos reales, volcados, contraseñas, tokens, claves ni datos personales.
- **Proyecto/evaluación:** repo limpio + instrucciones + commit + URL si procede.
- Git no sustituye contenidos de UF1844–UF1846 ni evaluación.

### IA

**Integrar como apoyo opcional**, siempre con comprobación. **No se aporta norma del centro; aplicarla si existe.**

Puede ayudar a:

- explicar conceptos + errores;
- proponer ejercicios + ejemplos + checklists;
- generar borradores de código, SQL, XML, EJS, OpenAPI o documentación para analizar;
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

- **Stack orientativo:** Node.js + Express + SQLite + EJS para SSR y `fetch` + DOM para CSR; alternativa equivalente si el centro lo exige. Los objetivos oficiales están por encima de la sintaxis concreta.
- **SSR con EJS:** el servidor genera HTML con plantillas (vistas, parciales, paso de datos, formularios, errores y escapado). EJS es el vehículo para entender el SSR; conceptos extrapolables a Pug, Handlebars, Blade o Thymeleaf. Evitar `<%- %>` con datos no confiables.
- **CSR con `fetch` + DOM:** el cliente consume JSON y construye/actualiza la interfaz con APIs seguras del DOM, eventos, estados de carga/error/vacío, accesibilidad y gestión de foco. Sin framework SPA obligatorio; React/Vue se presentan como evolución.
- **SSR, CSR e híbrido:** comparar primera carga, SEO, interactividad, autenticación, complejidad y mantenimiento; una página SSR puede incluir una isla CSR y un formulario SSR puede mejorar progresivamente con `fetch`.
- **Componente servidor (servlet):** rutas, controladores, middleware y servicios HTTP; **componente cliente (applet):** componente web que consume la API; **servicios distribuidos:** REST/OpenAPI/JWT/OAuth como práctica actual y SOAP/WSDL/UDDI/WS-Security/SAML/XACML como comparativa conceptual.
- **POO:** clases, encapsulación, herencia, polimorfismo, composición, interfaces, excepciones; genéricos y sobrecarga de forma conceptual o con TypeScript si se decide; sin atarse a una biblioteca.
- **SQL estándar:** SQLite para prácticas sin instalación; adaptar sintaxis si se usa MySQL/PostgreSQL. El objetivo es el estándar SQL y el acceso desde servidor, no un producto concreto.
- **XML:** estándar de intercambio y configuración; DTD/XSD, XPath, XSLT y análisis desde servidor con conciencia de seguridad (XXE).
- **Proyecto evolutivo:** misma aplicación/repositorio en las tres UFs; los conceptos se reaprovechan y se documentan.
- **Seguridad y licencias:** validar entradas, consultas preparadas, contraseñas con hash, secretos fuera de Git, cookies seguras, mínimo privilegio, dependencias con licencia compatible y sin datos personales reales.

## Fusión si hay solapes

- UF1844 sugeridas: S4 + S8 (diseño/pruebas y errores/pruebas unitarias).
- UF1845 sugeridas: S13 + S14 (XML) o S8 + S9 (objetos avanzados y otras estructuras).
- UF1846 sugeridas: S5 + S6 (seguridad en servicios).
- Conservar siempre **dos evaluaciones finales por UF** + condición de actividad complementaria.
- Si sobran sesiones: profundizar proyecto + pruebas + seguridad + documentación + integración.
- Contenidos obsoletos se omiten; objetivos equivalentes se cubren con Node.js/Express/EJS/`fetch` + POO + SQL/XML + REST + seguridad + documentación.
