# MF0493_3 — Implantación de aplicaciones web en entornos internet, intranet y extranet

**Módulo:** 90 h · **Sesión:** 4 h 15 min · pausas incluidas.

**Certificado:** IFCD0210 · **Familia:** Informática y comunicaciones.

**Módulo autónomo:** sin unidades formativas y sin prerrequisitos de MF0491_3 ni MF0492_3. Se trabaja sobre una **aplicación web base proporcionada por el docente**; si el alumnado cursó MF0492_3, puede utilizar su propio proyecto. [Volver al índice general](../README.md).

**Referencia:** BOE-A-2011-19503, Anexo VIII (ficha modificada por RD 628/2013). Contenidos históricos se adaptan a tecnología actual; objetivos se conservan.

**Organización:** módulo único de 90 h; **21 sesiones orientativas + resto**. Sin UF ni evaluaciones parciales: **Convocatoria1 + Convocatoria2 al final del módulo** (S20–S21).

**Enfoque práctico:** laboratorios con aplicación base, WordPress + LocalWP, Astro, GitHub Pages/Cloudflare Pages, Netlify Forms, Render, Docker y Apache. **Git transversal** en cada práctica.

**Stack orientativo:** Node.js + Express + SQLite + EJS/CSR para la aplicación base; Docker/Apache; WordPress/LocalWP; Astro; Netlify; Render; GitHub Actions. Enfoque en conceptos: las plataformas pueden sustituirse por otras equivalentes.

## Punto de partida y enfoque práctico

- **No se programa desde cero:** el alumnado no necesita construir la aplicación; la recibe como repositorio de aula y aprende a implantarla, protegerla, probarla, documentarla y versionarla.
- **App base principal:** aplicación Node.js + Express + SQLite con vistas EJS, componente CSR con `fetch`/DOM, formularios, autenticación básica, consumo de algún servicio y capa de acceso a datos. Cubre los elementos que exige C3 (marcas, guiones cliente, usabilidad/accesibilidad, integración, OOP servidor, acceso a datos, servicios web y rendimiento).
- **Aplicación propia si procede:** quien haya cursado MF0492_3 puede usar su proyecto siempre que el docente valide que cubre los elementos anteriores.
- **Laboratorios complementarios:** WordPress + LocalWP, Astro + GitHub Pages/Cloudflare Pages, Netlify Forms, Render, Docker y Apache. Se usan para comparar tipos de aplicación, CMS, sitios estáticos, serverless, PaaS y servidores.
- **Aprendizaje basado en hacer:** cada sesión combina conceptos breves con un laboratorio guiado, producto verificable, commit y checklist. Las prácticas alimentan el proyecto integrador V1/V2.
- **Git en todo el módulo:** ramas, commits pequeños, fusiones, conflictos, etiquetas, releases, changelog e integración con GitHub; no subir secretos, `.env`, datos personales ni artefactos innecesarios.
- **Plataformas sin coste obligatorio:** usar planes gratuitos o alternativas locales; verificar condiciones vigentes (suspensión por inactividad, límites, disco efímero). Si una plataforma falla o no está disponible, se documenta y se usa alternativa/local con capturas y logs.

## Proyecto integrador

- **Objetivo:** implantar, verificar y documentar la aplicación base como si se entregara a una organización real, demostrando C1, C2 y C3.
- **Hitos:** MF0493_3 no tiene UF; el proyecto se desarrolla en **S18 (V1)** y **S19 (V2)** y se alimenta de los laboratorios S1–S17. Evaluación global en S20–S21.
- **Evidencias mínimas:** repositorio con historial, ramas y etiquetas; contenedores Docker + Apache en local; despliegue en Render (preproducción/producción); configuración y secretos por entorno; seguridad revisada; backups/restauración; plan y ejecución de pruebas funcionales, integración, accesibilidad, seguridad y rendimiento; documentación técnica y de usuario, changelog, runbook y URL(s) de demo.
- **Laboratorios:** WordPress + LocalWP, Astro + Pages/Cloudflare, Netlify Forms, Docker + Apache y Render se documentan en el repositorio como anexos del proyecto.

## Correspondencia con criterios de evaluación

| Criterio | Sesiones principales | Evidencias |
|---|---|---|
| **C1 — Instalación y distribución** (CE1.1–CE1.2) | S1–S9, S11, S17–S20 | Requisitos, arquitectura, entornos, paquetes/imagen Docker, Apache, despliegue, configuración, seguridad y verificación |
| **C2 — Documentación y control de versiones** (CE2.1–CE2.2) | S3, S5–S9, S16–S20 | Repositorio con ramas/etiquetas, README, guías, API, diagramas, changelog, documentación generada y wiki/vídeo |
| **C3 — Métodos y juegos de pruebas** (CE3.1–CE3.2) | S12–S15, S17–S20 | Plan de pruebas, juegos de datos, tests funcionales/integración/API/E2E, accesibilidad, seguridad, carga y optimización |

## Herramientas transversales

### VS Code y terminal

- Editor HTML/CSS/JS/JSON/YAML/EJS/OpenAPI/Markdown/Dockerfile/conf Apache; extensiones, lint, formato y depuración.
- Terminal integrado para Git, npm, curl, Docker Compose, tests y despliegue; herramientas del navegador para DOM, red, formularios, accesibilidad y rendimiento.

### Git y GitHub

- **S1:** clonar/repo base, `.gitignore`, README y primer commit; ramas por práctica.
- **Cada práctica:** commits pequeños y atómicos con mensaje claro; revisar `git status`, `git diff`, `git log`; `git add`, `git commit`, `git push`, `git restore`.
- **S3 y S16–S19:** ramas, fusiones, conflictos, etiquetas/releases, changelog, líneas base, congelaciones y integración con GitHub/Actions.
- No subir `node_modules`, `.env`, secretos, claves, tokens, BD con datos reales, `dist/` innecesario ni datos personales.
- **Proyecto/evaluación:** repo limpio + instrucciones + historial + etiquetas + URL(s) y limitaciones documentadas.

### IA

**Apoyo opcional**, siempre con comprobación. **No se aporta norma del centro; aplicar la que exista.**

Puede ayudar a:

- explicar conceptos, errores de configuración, Apache, Docker, DNS/TLS o pruebas;
- proponer planes de pruebas, casos límite, checklists de seguridad y documentación;
- generar borradores de Dockerfile, `docker-compose.yml`, configuración Apache, workflows, tests o documentación para analizar;
- revisar logs, README, OpenAPI y evidencias.

Requisitos:

- **Entender + ejecutar + validar + corregir lo entregado.**
- No copiar sin verificar sintaxis, funcionalidad, seguridad, accesibilidad y licencia.
- No inventar versiones, APIs, resultados, URLs ni referencias.
- No introducir datos personales, reservados, contraseñas, tokens, cadenas de conexión, secretos ni volcados reales.
- No usar IA para falsear evidencia, respuestas, documentación ni evaluación.
- Confirmar normas del centro si existen; no suponer IA permitida o prohibida.

## Sesiones

---

### S1 — Internet, DNS, HTTP y puesta a punto del laboratorio

**Contenido**
- Historia y servicios de Internet: WWW, correo electrónico, transferencia de ficheros (FTP → SFTP/HTTPS), otros servicios; tecnología de Internet.
- Arquitectura TCP/IP frente a OSI; protocolos TCP, UDP, HTTP/HTTPS, DNS, SMTP (noción); direccionamiento IP y evolución; dominios, jerarquía y DNS.
- Ámbitos: Internet, intranet y extranet; consideraciones de seguridad y cortafuegos; cifrado TLS/HTTPS.
- Entorno de trabajo: VS Code, Node/npm, Git, Docker Desktop, navegador y cliente HTTP; clonado de la aplicación base.

**Práctica**
1. Comprobar versiones/herramientas del laboratorio (Node, npm, Git, Docker, navegador) y clonar el repositorio de la aplicación base; revisar README y estructura.
2. Crear una rama `docs/lab01`; inspeccionar con `curl -I`, `nslookup`/`dig` y herramientas del navegador una URL pública: DNS, IP, redirección, TLS, cabeceras, códigos y MIME.
3. Dibujar el recorrido cliente → DNS → servidor → aplicación → BD para una petición de la app base; registrar evidencias; commit `docs: lab internet y HTTP`.

**Producto:** informe breve de diagnóstico de red/HTTP/TLS + repo clonado + rama y commit.

**Comprobación:** [ ] servicios de Internet/TCP-IP/OSI · [ ] IP/dominios/DNS · [ ] HTTP/HTTPS y cabeceras · [ ] Internet/intranet/extranet y cortafuegos · [ ] entorno y app base clonada · [ ] commit en rama.

---

### S2 — Arquitectura web, servidores y ejecución local de la app base

**Contenido**
- World Wide Web: historia, arquitectura general, principios de diseño, componentes básicos y división en capas; cliente web, dispositivos, sistemas operativos y navegadores.
- Servidores web, de aplicaciones y de bases de datos: características, configuración y seguridad básica; servidores complementarios (correo, DNS, proxies, directorios/LDAP, mensajería, filtrado); infraestructura hardware/software.
- Cloud: IaaS, PaaS y SaaS; ventajas, inconvenientes y comparativa; conceptos de escalabilidad, balanceo de carga y alta disponibilidad.
- Organización de recursos de una aplicación web: programas, hojas de estilo, configuración, imágenes, documentos, librerías y otros archivos; estáticos frente a dinámicos.

**Práctica**
1. Instalar dependencias de la app base (`npm ci`/`npm install`) y arrancarla en local; localizar vistas EJS, módulos CSR, endpoints JSON, recursos estáticos en `public/`, ficheros de configuración y acceso a datos.
2. Recorrer el flujo principal con navegador y `curl`: clasificar respuestas (estático, SSR, JSON, descarga privada); anotar en un diagrama de arquitectura por capas.
3. Documentar requisitos de ejecución, variables y servicios necesarios; commit `docs: arquitectura y ejecución local`.

**Producto:** app base ejecutándose en local + diagrama de arquitectura y mapa de recursos.

**Comprobación:** [ ] arquitectura web/capas · [ ] servidores web/apps/BD y complementarios · [ ] nube IaaS/PaaS/SaaS y escalabilidad · [ ] recursos estáticos/dinámicos · [ ] app base ejecutada y rutas identificadas · [ ] commit.

---

### S3 — Entornos, configuración y flujo de trabajo con Git

**Contenido**
- Modelos de desarrollo y MVC; entornos de desarrollo, preproducción/pruebas y producción; políticas de desarrollo y pruebas; herramientas de desarrollo web de uso común.
- Configuración por entorno: `.env`, `.env.example`, variables de entorno, valores por defecto, secretos fuera de Git; estructura de directorios y ficheros de configuración.
- Control de versiones: definición, características, centralizado frente a distribuido; repositorios; commits atómicos; check-out; ramas (`branching`), fusiones (`merging`), etiquetas (`tagging`), líneas base (`baseline`); actualizaciones, congelaciones y conflictos; buenas prácticas y herramientas (Git/GitHub).

**Práctica**
1. Crear ramas `feature/config-dev` y `feature/config-preprod`; configurar la app base con variables de entorno para desarrollo y preproducción; añadir `.env.example` y comprobar que `.env` queda ignorado.
2. Provocar y resolver un conflicto controlado en README/config; fusionar, crear tag `v0.1.0` y línea base; documentar el flujo en `docs/git-workflow.md`.
3. Verificar `git status`, `git log --graph` y `git tag`; commit y push si hay remoto.

**Producto:** configuración por entornos + flujo Git documentado con ramas, conflicto resuelto y tag.

**Comprobación:** [ ] MVC y entornos · [ ] `.env`/`.env.example`/secretos · [ ] ramas/merge/conflicto · [ ] tag/línea base · [ ] `git log` y `git status` limpios · [ ] commit.

---

### S4 — WordPress + LocalWP: CMS, portales y tipos de aplicación

**Contenido**
- Evolución y tipos de aplicaciones informáticas: terminal, escritorio, cliente/servidor y web; ventajas, inconvenientes y comparativa; tecnologías y comparativa según tipo.
- Portales de Internet, gestores de contenidos, servidores de portales/documentales, contenidos multidispositivo, componentes y portlets (noción); características y comparativa de portales web de uso común.
- WordPress como CMS: instalación local con LocalWP, temas, plugins, usuarios/roles, medios, menús, permalinks, exportación/importación y copia de seguridad.

**Práctica**
1. Instalar LocalWP y crear un sitio WordPress local (por ejemplo, presentación de un proyecto o casa rural); configurar idioma, título, usuarios y roles.
2. Instalar un tema y un plugin útil; crear páginas, entradas, menú, imágenes y formulario de contacto; revisar estructura de ficheros y base de datos del sitio.
3. Exportar contenido/backup y documentar ventajas, riesgos y diferencias frente a una app a medida; commit `docs: laboratorio WordPress`.

**Producto:** sitio WordPress local funcional + backup/exportación + ficha comparativa.

**Comprobación:** [ ] tipos de aplicaciones y comparativa · [ ] portales/CMS/portlets (noción) · [ ] WordPress local operativo · [ ] usuarios/roles/contenido · [ ] backup/exportación · [ ] documentación/commit.

---

### S5 — Astro y publicación estática en GitHub Pages / Cloudflare Pages

**Contenido**
- Generadores de sitios estáticos y frameworks actuales; Astro: componentes, contenido, rutas, build y carpeta `dist/`; diferencias entre estático, SSR, CSR y sitios generados.
- Alojamiento estático: GitHub Pages, Cloudflare Pages y Netlify como alternativas; despliegue desde Git, ramas, builds, URLs y límites del plan gratuito.
- Recursos y rendimiento estático: HTML/CSS/JS, imágenes, fuentes, rutas relativas/absolutas, SEO y accesibilidad básica.

**Práctica**
1. Crear un sitio Astro pequeño (landing o portfolio relacionado con el proyecto) con componentes, una colección o datos JSON/YAML y estilos; ejecutar `npm run build` y revisar `dist/`.
2. Publicar el sitio en GitHub Pages o Cloudflare Pages desde el repositorio; resolver la ruta/base si es necesario y comprobar la URL pública.
3. Documentar el flujo de build/despliegue y comparar con la app base dinámica; commit y tag `lab-astro-v1`.

**Producto:** sitio Astro compilado + URL pública estática + comparativa estático/dinámico.

**Comprobación:** [ ] Astro/componentes/build · [ ] `dist/` y recursos · [ ] publicación en Pages/Cloudflare · [ ] URL comprobada · [ ] comparativa estático/SSR/CSR · [ ] documentación/commit.

---

### S6 — Netlify y Netlify Forms: despliegue continuo y serverless

**Contenido**
- Plataformas PaaS/serverless para frontend: Netlify, deploy previews, despliegue continuo desde Git, variables de entorno y dominios.
- Netlify Forms: formularios HTML, atributos `data-netlify`, detección en build, envío, validación, spam/honeypot, notificaciones y límites del plan gratuito.
- Comparativa de estrategias de formularios: servidor propio (SSR/API), Netlify Forms y servicios de terceros; privacidad, validación cliente/servidor y evidencias.

**Práctica**
1. Añadir al sitio Astro o página estática un formulario con `data-netlify="true"` y honeypot; desplegarlo en Netlify conectado a GitHub y activar deploy previews.
2. Enviar una prueba válida e inválida, comprobar la recepción en el panel de Netlify y documentar el flujo; añadir aviso de privacidad y alternativa sin JS si procede.
3. Documentar comparativa y limitaciones; commit `docs: laboratorio Netlify Forms`.

**Producto:** formulario Netlify Forms funcionando en URL pública + evidencias + comparativa.

**Comprobación:** [ ] deploy continuo/Git · [ ] formulario detectado y enviado · [ ] honeypot/validación/privacidad · [ ] deploy preview o rama · [ ] comparativa formularios · [ ] documentación/commit.

---

### S7 — Despliegue de la app base en Render: entornos, configuración y rollback

**Contenido**
- Proceso de despliegue: artefactos, build, dependencias y lockfile, scripts de arranque, migraciones/seed, health checks, logs, variables de entorno, rollback y verificación.
- Cloud y hosting: comparativa IaaS/PaaS/SaaS, Render/Railway/Fly.io/VPS, dominios y DNS, TLS/certificados, entornos de preproducción y producción; límites de planes gratuitos.
- Checklist de despliegue: requisitos, estructura de directorios, servicios necesarios, parámetros de servidor/cliente, seguridad, paquete/entrega y verificación.

**Práctica**
1. Preparar la app base para desplegar: script `start`, puerto desde entorno, `/salud`, `.env.example`, datos sintéticos, build si procede y README de despliegue.
2. Crear un servicio en Render (preproducción) conectado a GitHub; configurar variables de entorno, comprobar logs, `/salud` y flujo principal en la URL pública.
3. Simular un rollback/redespliegue (o documentar el procedimiento con tag anterior), registrar evidencias y commit `docs: despliegue Render`.

**Producto:** app base desplegada en Render + checklist/URL + evidencia de logs y rollback.

**Comprobación:** [ ] build/artefacto/start · [ ] variables/secretos · [ ] `/salud` y logs · [ ] flujo principal en URL · [ ] rollback/redespliegue documentado · [ ] checklist/commit.

---

### S8 — Docker I: contenedores para la aplicación base

**Contenido**
- Contenedores frente a máquinas virtuales; imágenes, capas, registros, contenedores, puertos, variables de entorno, volúmenes y redes.
- Dockerfile: imagen base, dependencias, usuario no root, `COPY`, `WORKDIR`, `EXPOSE`, `CMD`, `.dockerignore`, buenas prácticas y salud del contenedor.
- Persistencia de datos en contenedores (volúmenes) y configuración; relación con entornos y despliegue.

**Práctica**
1. Escribir `Dockerfile` y `.dockerignore` para la app base (Node/Express + SQLite); construir la imagen y ejecutarla publicando el puerto y usando variables de entorno.
2. Añadir volumen para la BD/ficheros persistentes y `HEALTHCHECK`; verificar `/salud`, logs, reinicio y pérdida/recuperación de datos de demo.
3. Documentar imagen, comandos y tamaño; commit `feat: dockerfile app base`.

**Producto:** imagen Docker funcional + volumen persistente + evidencia de healthcheck y logs.

**Comprobación:** [ ] Dockerfile y capas · [ ] build/run/puertos · [ ] variables/volúmenes · [ ] healthcheck · [ ] usuario no root/buenas prácticas · [ ] documentación/commit.

---

### S9 — Docker Compose + Apache: servidor web y proxy inverso

**Contenido**
- Docker Compose: servicios, redes, dependencias, variables, volúmenes y arranque conjunto.
- Apache HTTP Server: función de servidor web; `DocumentRoot`, host virtual (`VirtualHost`), `Alias`, MIME, `Options -Indexes`, ficheros estáticos, compresión y caché; directivas básicas de seguridad.
- Apache como proxy inverso de la app (`mod_proxy`, `ProxyPass`); TLS/HTTPS y certificados (noción/práctica local); comparación Apache frente a Nginx y frente a `express.static`; verificación de recursos, cabeceras y logs.

**Práctica**
1. Crear `docker-compose.yml` con la app base (Node) y Apache; configurar una red interna, volumen(es) y variables de entorno.
2. Configurar Apache con un host virtual que sirva estáticos del prototipo (con `Options -Indexes`) y actúe como proxy inverso de la app; probar la URL local, `/salud`, cabeceras, compresión y 404.
3. Revisar logs de Apache/app, añadir una comprobación TLS local autofirmada si el entorno lo permite o documentar HTTPS; comparar acceso directo y tras Apache; commit `feat: compose y apache`.

**Producto:** `docker-compose.yml` + configuración Apache funcional + evidencias de proxy/estáticos/logs.

**Comprobación:** [ ] Compose/redes/volúmenes · [ ] VirtualHost/estáticos/MIME · [ ] `Options -Indexes` y seguridad · [ ] proxy inverso a la app · [ ] TLS o plan documentado · [ ] logs/evidencias/commit.

---

### S10 — Seguridad de la aplicación web y hardening

**Contenido**
- Niveles de seguridad y estándares; identificación, autenticación y autorización; certificados digitales; sesiones, conservación de sesiones, Single Sign-On y Single Sign-Out (concepto).
- OWASP y riesgos comunes: XSS, CSRF, inyección SQL, IDOR, exposición de datos/errores, dependencias vulnerables, fuerza bruta; validación/saneamiento, consultas preparadas, cookies seguras y cabeceras (CSP, HSTS, etc.).
- Seguridad en el despliegue: secretos por entorno, mínimo privilegio, usuario no root en Docker, configuración Apache, HTTPS, backups de secretos, política de contraseñas y datos sintéticos.

**Práctica**
1. Auditar la app base y el entorno Apache/Docker: `npm audit`, revisión de cabeceras/cookies, validación, control de acceso a rutas/ficheros, usuario del contenedor y exposición de configuración.
2. Corregir al menos dos riesgos reales (por ejemplo, cabeceras, cookie, CSRF, mensaje de error, permisos o dependencia); añadir checklist de seguridad al README.
3. Probar intentos inválidos (XSS/CSRF/IDOR básico o acceso a fichero privado) antes y después; registrar evidencia y commit `fix: hardening de seguridad`.

**Producto:** informe breve de auditoría + correcciones + checklist de seguridad.

**Comprobación:** [ ] estándares/autenticación/autorización · [ ] sesiones/SSO (concepto)/cookies · [ ] OWASP y pruebas inválidas · [ ] secreto/mínimo privilegio/Docker/Apache · [ ] corrección y retest · [ ] evidencia/commit.

---

### S11 — Datos, copias de seguridad, logs y monitorización

**Contenido**
- Servidor de bases de datos en la arquitectura web; configuración de acceso, migraciones, seed y datos sintéticos; integridad y confidencialidad; protección de datos personales (minimización, anonimización).
- Copias de seguridad y restauración: tipos, frecuencia, ubicación, verificación, plan de recuperación y recuperación ante desastres; backups en Docker/Render/BD gestionada.
- Operación: logs de aplicación/Apache/Docker, ruta `/salud`, monitorización básica, alertas, análisis de incidencias, plan de rollback y runbook.

**Práctica**
1. Documentar y ejecutar creación de BD, migración/seed y backup de la app base (desde volumen Docker o BD del entorno); simular pérdida y restaurar, verificando integridad.
2. Revisar logs de aplicación, Apache y contenedores; comprobar `/salud` y configurar una monitorización básica (script comprobando `/salud` o servicio de monitorización gratuito si está disponible).
3. Crear `docs/runbook.md` con backup/restore, rollback, logs y contactos/limitaciones; commit `docs: operación y recuperación`.

**Producto:** backup/restauración verificada + runbook + evidencia de logs y healthcheck.

**Comprobación:** [ ] configuración BD/migración/seed · [ ] integridad/confidencialidad · [ ] backup y restore real · [ ] logs/monitorización/`/salud` · [ ] runbook de rollback · [ ] commit.

---

### S12 — Pruebas I: planificación, juegos de datos y automatización

**Contenido**
- Características de un proceso de pruebas; métodos y tipos: funcionales, estructurales, integración con sistemas externos, usabilidad y accesibilidad, detección de errores/caja negra, seguridad, rendimiento (carga/estrés), integridad de datos.
- Diseño y planificación: objetivos, alcance, estrategia, casos, criterios de aceptación, entornos, datos sintéticos, confidencialidad y gestión de evidencias.
- Automatización: herramientas de test unitario/integración/API/E2E, CI, cobertura; ramas de trabajo y trazabilidad.

**Práctica**
1. Crear `docs/plan-pruebas.md` para la app base cubriendo todos los elementos de C3 (marcas/EJS, JS/DOM, usabilidad/accesibilidad, integración, OOP servidor, acceso a datos, servicios web, rendimiento y optimización).
2. Diseñar juegos de datos sintéticos y casos felices/error/límite; preparar BD de test y scripts de siembra; no usar datos personales reales.
3. Configurar el runner de pruebas del proyecto (por ejemplo `node:test`, Vitest o equivalente) en rama `test/plan`; ejecutar una prueba de humo; commit `test: plan y datos de prueba`.

**Producto:** plan de pruebas + juegos de datos + runner configurado + prueba de humo.

**Comprobación:** [ ] tipos/métodos de prueba · [ ] estrategia y casos · [ ] datos sintéticos/confidencialidad · [ ] BD de test/seed · [ ] runner/automatización · [ ] rama/commit.

---

### S13 — Pruebas II: funcionales, integración, API y E2E

**Contenido**
- Pruebas funcionales y estructurales; pruebas unitarias de componentes OOP del servidor y de la capa de acceso a datos; pruebas de integración de API y servicios web (con mocks si hay terceros).
- Pruebas del cliente: documentos HTML/EJS y CSS, componentes JavaScript, DOM y formularios; pruebas E2E de flujos de usuario.
- Automatización en local y en CI; evidencias, resultados, cobertura básica y correlación con casos del plan.

**Práctica**
1. Implementar pruebas unitarias de un componente OOP y del repositorio/acceso a datos (incluyendo transacción o error) y pruebas de API con casos válido/inválido/no autorizado.
2. Añadir una prueba E2E de un flujo principal (por ejemplo Playwright o equivalente: vista SSR/formulario o componente CSR) y una prueba de integración con servicio externo usando mock; ejecutar toda la batería.
3. Registrar resultados, corregir fallos y actualizar plan; commit `test: funcionales, integración y E2E`.

**Producto:** batería de pruebas funcionales/integración/API/E2E + informe de resultados.

**Comprobación:** [ ] OOP servidor · [ ] acceso a datos/transacción · [ ] API/servicios web/mocks · [ ] cliente HTML/CSS/JS/DOM/formularios · [ ] E2E · [ ] resultados/commit.

---

### S14 — Pruebas III: usabilidad, accesibilidad y seguridad

**Contenido**
- Evaluación de usabilidad y accesibilidad: WCAG básico, teclado, foco, contraste, zoom, lector de pantalla (noción), formularios accesibles, mensajes de error, estructura semántica; herramientas Lighthouse, axe DevTools, validadores HTML/CSS.
- Pruebas de seguridad: revisión de autenticación/autorización, sesiones, CSRF/XSS, cabeceras, dependencias, exposición de ficheros; OWASP ZAP baseline o comprobaciones manuales/curl.
- Registro de incidencias: severidad, evidencia, remediación, retest y documentación; integración con Git y plan de pruebas.

**Práctica**
1. Ejecutar Lighthouse/axe y revisión manual con teclado y zoom sobre las vistas EJS y el componente CSR; registrar problemas de accesibilidad/usabilidad con evidencia.
2. Ejecutar comprobaciones de seguridad (ZAP baseline si está disponible o batería `curl`/manual: cabeceras, cookies, CSRF, IDOR, errores) y priorizar hallazgos.
3. Corregir al menos dos problemas, repetir las pruebas (retest), actualizar `docs/plan-pruebas.md` y commit `test: accesibilidad, usabilidad y seguridad`.

**Producto:** informe de auditoría a11y/usabilidad/seguridad + correcciones + evidencias de retest.

**Comprobación:** [ ] usabilidad y teclado · [ ] accesibilidad (Lighthouse/axe/contraste/foco) · [ ] seguridad (cabeceras, auth, CSRF/IDOR) · [ ] severidad/evidencia · [ ] remediación/retest · [ ] commit.

---

### S15 — Pruebas IV: rendimiento, carga y optimización

**Contenido**
- Pruebas de rendimiento: carga y estrés, usuarios concurrentes, tiempos de respuesta, throughput, tasa de errores, percentiles y estadísticas; herramientas (k6, Artillery, Autocannon, Lighthouse, pruebas de Apache/BD).
- Cuellos de botella y optimización: estáticos y caché, compresión, cabeceras, consultas e índices, conexiones, tamaño de recursos, configuración de Apache/Docker y despliegue.
- Registro de métricas antes/después, interpretación de resultados, límites del entorno (local frente a plataforma) y evidencia reproducible.

**Práctica**
1. Ejecutar una prueba de carga o estrés contra la app base (Docker/Apache local o URL de Render) con un escenario de usuarios concurrentes y registrar métricas de línea base.
2. Aplicar al menos una optimización (por ejemplo caché/compresión de estáticos, índice/consulta, carga diferida de recursos o ajuste de contenedor) y repetir la prueba en condiciones equivalentes.
3. Comparar antes/después con tabla y conclusiones; documentar limitaciones y commit `perf: prueba de carga y optimización`.

**Producto:** informe de rendimiento antes/después + optimización aplicada + evidencias reproducibles.

**Comprobación:** [ ] carga/estrés y métricas · [ ] escenario/usuarios concurrentes · [ ] cuellos de botella · [ ] optimización aplicada · [ ] comparación y limitaciones · [ ] commit.

---

### S16 — Documentación I: README, arquitectura, usuario y API

**Contenido**
- Características e importancia de la documentación en el ciclo de vida; organización y estructura básica de documentos; estándares; formatos de documentación.
- Tipos: requerimientos, arquitectura y diseño, técnica, de usuario (tutoriales, por temas, glosario) y comercial; documentación en aplicaciones y formatos de ayuda.
- Buenas prácticas: Markdown, diagramas (Mermaid), README, guía de instalación/uso, API (OpenAPI), changelog, gestión de versiones de documentos y actualización.

**Práctica**
1. Completar el README de la app base/proyecto: descripción, requisitos, instalación local, Docker/Compose, Apache, variables de entorno, despliegue Render, URLs, pruebas y licencia.
2. Crear guía de usuario, diagrama de arquitectura/despliegue, documentación de API (OpenAPI o equivalente) y changelog inicial enlazado a tags de Git.
3. Versionar la documentación con tag/commit, revisar enlaces y ortografía; commit `docs: documentación técnica y de usuario`.

**Producto:** README completo + guía de usuario + arquitectura + API + changelog versionado.

**Comprobación:** [ ] tipos/estructura/estándares · [ ] README instalación/uso · [ ] arquitectura/despliegue · [ ] API OpenAPI · [ ] guía usuario/changelog · [ ] versionado/enlaces/commit.

---

### S17 — Documentación II, CI/CD y preparación del proyecto

**Contenido**
- Documentación en código y generación automática (JSDoc y generadores); documentación en línea y colaborativa (wikis); tutoriales y vídeotutoriales; actualizaciones y mantenimiento documental.
- Integración continua y entrega: GitHub Actions (lint, tests, build, artefacto, deploy si procede), ramas, revisión, etiquetas/releases, congelaciones y buenas prácticas.
- Revisión final de C1/C2/C3: checklist de requisitos, evidencias, riesgos, preparación del proyecto V1/V2 y del supuesto práctico de evaluación.

**Práctica**
1. Generar documentación de código con JSDoc o herramienta equivalente y publicarla/enlazarla; crear una wiki o página colaborativa y un vídeotutorial breve de instalación/uso.
2. Crear un workflow de GitHub Actions que instale dependencias, ejecute pruebas (y build/artefacto si procede); activar/revisar una release/tag y actualizar changelog.
3. Revisar checklist C1/C2/C3, enlazar todas las evidencias en README y preparar la entrega/ensayo del proyecto; commit `docs: generación, CI y preparación`.

**Producto:** docs generadas + wiki/vídeo + workflow CI + release + checklist de proyecto.

**Comprobación:** [ ] generador/documentación en código · [ ] wiki/vídeo · [ ] GitHub Actions ejecutado · [ ] release/tag/changelog · [ ] checklist C1/C2/C3 · [ ] commit.

---

### S18 — Proyecto integrado — V1

**Contenido:** síntesis de C1 y C2; implantación inicial de la aplicación base.

**Práctica**
1. Definir alcance, requisitos de instalación/distribución y arquitectura del proyecto (app base del docente o proyecto propio validado); crear rama `release/v1` y checklist.
2. Preparar entorno local reproducible con Docker Compose + Apache, variables de entorno, `/salud`, BD con seed y backup; desplegar preproducción en Render y documentar URL/limitaciones.
3. Aplicar seguridad base y plan de pruebas inicial (plan + datos sintéticos + primeras pruebas funcionales/integración); completar README, runbook inicial y documentación; tag `v1.0.0`; commit `proyecto: implantación v1`; demo.

**Producto:** proyecto V1 implantado (local Docker/Apache + Render) + repo + URL + documentación y pruebas iniciales.

**Comprobación:** [ ] requisitos/arquitectura/rama · [ ] Compose+Apache/entornos/config · [ ] despliegue Render/`/salud`/logs · [ ] seguridad/backup/seed · [ ] plan/pruebas iniciales · [ ] README/runbook/tag/Git.

---

### S19 — Proyecto integrado — V2

**Contenido:** verificación completa C3, documentación final y entrega.

**Práctica**
1. Completar la batería de pruebas: funcionales, integración/API/E2E, usabilidad/accesibilidad, seguridad y rendimiento; corregir defectos y registrar evidencias/retest.
2. Optimizar lo detectado (estáticos/caché/consultas/configuración), revisar hardening de Apache/Docker/secretos y comprobar backup/restore y rollback.
3. Cerrar documentación (README, guía de usuario, API, wiki/vídeo, changelog, runbook), actualizar CI/release y desplegar V2 en Render con URL final; revisar checklist C1/C2/C3, limpiar repo/datos reales y tag `v2.0.0`; commit `proyecto: implantación v2`; preparar entrega y demo.

**Producto:** proyecto V2 implantado y verificado + documentación completa + evidencias + URL final + repo limpio.

**Comprobación:** [ ] pruebas funcionales/integración/API/E2E · [ ] accesibilidad/seguridad/rendimiento con retest · [ ] optimización y backup/restore · [ ] documentación/CI/release · [ ] despliegue final/URL · [ ] checklist C1/C2/C3 y Git.

---

## Evaluación MF0493_3

### S20 — Convocatoria1 — evaluación teórica + práctica

**Contenido**
- C1; CE1.1–CE1.2. C2; CE2.1–CE2.2. C3; CE3.1–CE3.2.
- Internet, arquitectura web, servidores y cloud; entornos y configuración; Git y versionado; despliegue, Docker, Apache y plataformas; seguridad; backups, logs y monitorización; métodos y tipos de prueba; documentación.

**Práctica:** examen teórico + supuesto práctico sobre la aplicación base (establecer requisitos de instalación/distribución, preparar paquete/Docker/Apache y configuración, desplegar en plataforma, aplicar seguridad, diseñar y ejecutar juegos de pruebas funcionales/integración/accesibilidad/seguridad/rendimiento, documentar y versionar) + verificación.

**Producto:** prueba + proyecto/artefacto implantado + documentación + repo con evidencias y URL.

**Comprobación:** todos los objetivos C1/CE1.1–CE1.2, C2/CE2.1–CE2.2 y C3/CE3.1–CE3.2; no actividad complementaria en esta sesión.

### S21 — Convocatoria2 — evaluación teórica + práctica / actividad complementaria

**Si no se aprobó Convocatoria1**
- Recuperación; profundización; evaluación teórica + práctica.

**Si todos aprobaron Convocatoria1**
- Actividad complementaria:
  - reto integrador; auditoría completa; mejora documentada; clínica; demostración; prueba con usuario; despliegue en una plataforma alternativa.
- No sustituye recuperación para quien no aprobó Convocatoria1.

**Práctica / producto:** recuperación + prueba **o** actividad complementaria + entrega.

**Comprobación:** resultado registrado; documentación; repo/commit si aplica. Puede ser sesión breve.

---

## Enfoque por conceptos y adaptación tecnológica

- **Aplicación base y aprendizaje práctico:** la app base del docente (Node.js + Express + SQLite + EJS/CSR) permite practicar implantación, verificación y documentación sin programar desde cero; si el alumnado cursó MF0492_3 puede reutilizar su proyecto. El foco está en los procesos y evidencias de C1/C2/C3, no en una plataforma concreta.
- **Internet y arquitectura:** TCP/IP, DNS, HTTP/HTTPS, dominios, intranet/extranet, cortafuegos, capas y servidores; cloud IaaS/PaaS/SaaS, escalabilidad, balanceo y alta disponibilidad; conceptos actuales de TLS/certificados, proxies, sesiones y SSO.
- **Diversidad de plataformas:** WordPress + LocalWP (CMS/portales), Astro + GitHub Pages/Cloudflare Pages (estático), Netlify Forms (serverless), Render (PaaS) y Docker + Apache (servidores/proxy inverso). Las herramientas pueden sustituirse por otras equivalentes si el centro lo requiere; el objetivo es comparar enfoques y saber documentar el elegido.
- **Contenidos históricos:** FTP, LDAP, portlets, aplicaciones de terminal, servidores de mensajería o antivirus se tratan como conceptos/comparativa y se actualizan con SFTP/HTTPS, SSO/OIDC, CMS actuales, PWA/SSG/SSR/CSR, contenedores y servicios en la nube.
- **Control de versiones:** Git como columna vertebral (ramas, fusiones, conflictos, etiquetas, releases, changelog, CI); no reescribir historial y no subir secretos, dependencias ni datos reales.
- **Verificación:** pruebas funcionales, estructurales, integración, usabilidad/accesibilidad, caja negra, seguridad, rendimiento y datos; herramientas actuales (Node test/Vitest, Supertest, Playwright, Lighthouse, axe, ZAP, k6/Autocannon) y evidencias reproducibles.
- **Seguridad y datos:** sin datos personales reales; credenciales por variables de entorno; mínimo privilegio; HTTPS; backups/restore; límites de planes gratuitos y alternativas locales.
- **Documentación:** README, guías de usuario, API OpenAPI, diagramas, runbook, changelog, docs generadas, wiki y vídeotutoriales; versionada y actualizada con el código.
- **Límite con MF0492_3:** aquí se realiza la implantación formal y la verificación/documentación completas; MF0492_3 se centra en el desarrollo del entorno cliente/servidor y su despliegue ligero de portfolio.

## Fusión si hay solapes

- MF0493_3 no tiene UF: si falta tiempo, sugeridas **S13 + S14** (pruebas funcionales/integración y usabilidad/seguridad) o **S16 + S17** (documentación), conservando siempre S18–S19 y las dos evaluaciones S20–S21.
- Si sobran sesiones: profundizar Docker/Apache, CI/CD, pruebas de rendimiento, accesibilidad o documentación.
- Contenidos obsoletos se omiten; objetivos equivalentes se cubren con entorno actual: internet/HTTP/DNS, entornos, Git, Docker/Apache, plataformas, seguridad, backups, pruebas, documentación y CI/CD.
