# Base de conocimiento — Ricardo Ramírez

> Documento de referencia sobre el perfil profesional de Ricardo Ramírez.
> Fuentes: perfil de LinkedIn (`linkedin.com/in/ramirez-ricardo-dev`) y GitHub (`github.com/SHRicard`).
> Última actualización: 27 de noviembre de 2026.
> Uso previsto: contexto para asistentes de IA, armado de CV, cartas de presentación, entrevistas, portfolio y respuestas a reclutadores.

---

## 1. Datos básicos

| Campo | Valor |
|---|---|
| Nombre | Ricardo Ramírez |
| Rol | Full Stack & Mobile Developer |
| Titular de LinkedIn | Full Stack & Mobile Developer · React · React Native · TypeScript · Node.js · +4 años llevando productos web y móviles a producción |
| Ubicación | Buenos Aires, Argentina (GMT-3) |
| Modalidad | Remoto |
| Empresa actual | Docmovi (sector salud / healthtech), desde noviembre de 2022 |
| Experiencia | +4 años en desarrollo web y mobile en producción |
| Sector principal | Healthtech |
| Idiomas | Español nativo · Inglés básico |
| Estado de búsqueda | Abierto a ofertas (visible solo para reclutadores) |
| Puestos buscados | Desarrollador web, Desarrollador front-end, Programador full stack, Desarrollador Android, Desarrollador de aplicaciones móviles |

### Enlaces

- LinkedIn: https://www.linkedin.com/in/ramirez-ricardo-dev/
- GitHub: https://github.com/SHRicard (usuario `SHRicard`)
- Sitio personal: https://www.ramirezricardo.com.ar/
- Empresa: https://docmovi.com/

### Presencia en redes

- LinkedIn: 2.639 seguidores, más de 500 contactos.
- GitHub: 7 seguidores, 3 logros.

---

## 2. Resumen profesional

Desarrollador Full Stack con más de 4 años construyendo aplicaciones web y móviles en producción, de punta a punta. Trabaja en el sector salud: desarrolló una plataforma desde cero hasta producción (REST911, más de 4.500 usuarios registrados) y participó en migraciones de Meteor.js a React Native y de PHP legacy a un stack moderno.

- **Frontend:** React y TypeScript. Prioriza interfaces claras, componentes reutilizables y la experiencia de usuario.
- **Mobile:** React Native y Expo, con todo lo que rodea al producto: builds, entornos (dev / demo / prod), firma de apps y publicación en tiendas.
- **Backend:** APIs con Node.js, Express, NestJS y TypeScript sobre MongoDB y PostgreSQL. Le interesa en especial la arquitectura: autenticación, roles y permisos bien modelados, validaciones en el servidor y seguridad desde el primer día.
- **IA aplicada:** integra modelos de OpenAI (ChatGPT) y Anthropic (Claude) y servicios de voz como ElevenLabs. Los usa para transcribir audio, generar tareas automáticamente y responder consultas en lenguaje natural sobre contenido propio. También hace integraciones con Google Drive, OneDrive, Notion y WhatsApp, y desarrolla **servidores MCP (Model Context Protocol)** con autenticación OAuth para que ChatGPT y Claude consulten datos propios de forma segura.

**Principales aptitudes (destacadas en LinkedIn):** React.js · Node.js · TypeScript · React Native · Inteligencia artificial.

**Lema (de su README de GitHub):** "El código es poesía, y cada app una historia que contar".

---

## 3. Experiencia laboral

### Desarrollador Full Stack — Docmovi
**Jornada completa · Remoto · Provincia de Buenos Aires · nov. 2022 – actualidad (más de 4 años)**

Llegó a Docmovi desde una pasantía que se convirtió en trabajo fijo. Desarrolla y mantiene varias aplicaciones web y móviles en producción del ecosistema de la empresa, que es del sector salud.

**REST911 (producto principal)**
- Desarrolló la plataforma prácticamente en su totalidad, desde las primeras funcionalidades hasta producción.
- Cubre atención médica, gestión de insumos y control de móviles (flota de vehículos).
- Hoy da soporte a **más de 4.500 usuarios registrados**.

**Apps móviles Profesional y Paciente**
- Participó en su creación con React Native, Expo, Redux Toolkit, LoopBack 4 y TypeScript.
- Migró funcionalidades desde apps hechas en Meteor.js y desde la app web a Android.
- Separarlas en apps propias mejoró la estabilidad y el rendimiento del sistema.

**Cobro REST911 (en desarrollo)**
- Participa en la app de pagos de la plataforma.
- Migra un sistema legacy en PHP a una app web y móvil con React, Node.js y PostgreSQL.

**Integraciones**
- **WhatsApp Business API:** envío de informes médicos a pacientes con plantillas aprobadas por Meta.
- **Alertas de flota** por WhatsApp y email: vencimientos de mantenimiento, documentación, kilometraje y fallas.
- **Geolocalización:** seguimiento de la flota en tiempo real (posición, kilometraje, exceso de velocidad e historial de rutas) con visualización en mapa.

**Seguridad y control de acceso**
- Sistema con **más de 15 roles**, permisos y vistas diferenciadas.
- JWT y cifrado de contraseñas.

**Otros**
- Generación de PDF (informes y recetas médicas) y exportación de datos en CSV.
- Módulo de **planificación de flota**: asigna cada móvil a un destino, por un período y con un responsable, validando que las fechas no se solapen. Las métricas las resolvió con CSS puro para no sumar una librería de gráficos.

**Stack en Docmovi:** React, React Native, Expo, TypeScript, JavaScript, Node.js, MongoDB, PostgreSQL, Meteor.js, LoopBack 4, Redux Toolkit, APIs REST.

**Metodología:** ágil, con tareas en Jira, flujo de Git por ramas, Pull Requests y revisión de código.

---

## 4. Stack técnico

| Área | Tecnologías |
|---|---|
| Lenguajes | TypeScript, JavaScript, HTML5, CSS, SASS |
| Frontend web | React (18/19), React Hooks, Redux Toolkit, RTK Query, redux-persist, React Hook Form, Zod, TailwindCSS, Bootstrap, Materialize CSS, Vite, Webpack, Rspack |
| Mobile | React Native, Expo (SDK 55), Expo Router, React Navigation, EAS Build, expo-dev-client, React Native Paper, react-native-web, Bluetooth LE (react-native-ble-plx), expo-sqlite, expo-secure-store, expo-audio |
| Backend | Node.js, Express (4/5), NestJS, LoopBack 4, Meteor.js, APIs REST, Server-Sent Events (SSE), Swagger |
| Bases de datos | MongoDB / Mongoose (incluye Decimal128, índices parciales y operaciones atómicas), PostgreSQL, MongoDB Atlas |
| Autenticación y seguridad | JWT (access + refresh), bcrypt, Google OAuth / Google Sign-In, login con Mercado Pago, helmet, CORS, express-rate-limit, cifrado, RBAC con más de 15 roles |
| Almacenamiento y medios | Cloudinary (imágenes, PDF, marca de agua), AWS S3 (URLs prefirmadas), ffmpeg |
| IA | OpenAI API (transcripción, resúmenes, chat, embeddings, búsqueda semántica), Anthropic Claude, ElevenLabs, LLMs, servidores MCP con OAuth |
| Integraciones | WhatsApp Business API, geolocalización y mapas, email SMTP, Google Drive, OneDrive, Notion |
| Calidad | Jest, Vitest, ESLint (con reglas de arquitectura), Prettier, `tsc --noEmit`, tests de concurrencia |
| Infraestructura y deploy | Render, Vercel, Docker / docker compose, EAS, UptimeRobot / cron-job.org |
| Herramientas | Git, GitHub, Jira, Postman, VS Code, Android Studio, GitHub Copilot, Replit Agent, Wispr Flow, Adobe Express |

### Aptitudes registradas en LinkedIn (52 en total, entre ellas)

Protocolo de contexto de modelo (MCP) · Modelos de lenguaje de gran tamaño (LLM) · ElevenLabs · Anthropic Claude · API de OpenAI · Inteligencia artificial · Desarrollo de Android · Expo.io · JWT · APIs RESTful · Desarrollo móvil · Jira · LoopBack.io · Redux Toolkit · TailwindCSS · React Native · Programación de aplicaciones · Express.js · Materialize CSS · CSS · React.js · Node.js · TypeScript · MongoDB · PostgreSQL · SASS · HTML5 · React Hooks · Habilidades sociales · Resolución de problemas.

### Entorno de trabajo personal

- Notebook Lenovo Legion 5 Pro 16ARH7H: AMD Ryzen 7 6800H, 16 GB de RAM, AMD Radeon 680M + NVIDIA RTX 3060.
- Ubuntu 24.04 LTS, GNOME, bash, VS Code.

---

## 5. Proyectos

### 5.1 Panadería Digital — app móvil + catálogo web (en producción)
**Cliente real, en uso diario.**
Repos: [PANADERIA-FRONT](https://github.com/SHRicard/PANADERIA-FRONT) · [PANADERIA-BACK](https://github.com/SHRicard/PANADERIA-BACK)

- **El problema:** una panadería anotaba los pedidos en un cuaderno y en muchos chats de WhatsApp.
- **App Android para la dueña:** pedidos con seña, agenda con tope de producción por día, productos con fotos, recetas con el costo real por unidad, insumos y métricas del negocio.
- **Catálogo web para clientes:** se comparte por WhatsApp. El cliente arma su pedido, elige para qué día lo quiere y ve los datos de pago.
- **Una sola base de código** en React Native + Expo para la app y la web (react-native-web, Expo Router).
- **Reglas de negocio:**
  - la web no ofrece un día si la producción ya está completa;
  - un pedido no se duplica si el cliente toca dos veces;
  - el precio lo calcula el servidor, no el celular;
  - cada producto tiene un tiempo de anticipación.
- **Backend:** Node.js, Express, TypeScript, MongoDB (Mongoose), Cloudinary con marca de agua en las fotos, JWT, recuperación de contraseña por código enviado por email, logs de seguridad con aviso de IP sospechosa, listas paginadas y filtros, scripts de semillas y migraciones, y un script `run.sh` que verifica el entorno antes de arrancar.
- **Deploy:** API en Render, web en Vercel y base en MongoDB Atlas.
- **Documentación:** manual de usuario de **113 páginas** para una usuaria que no viene del mundo IT.
- **Stack:** React Native · Expo · TypeScript · Redux Toolkit · Node.js · Express · MongoDB · Cloudinary · JWT.

### 5.2 useTeam Pocket — asistente de notas de voz con IA
Repos: [POKET-FRONT](https://github.com/SHRicard/POKET-FRONT) · [POKET-BACK](https://github.com/SHRicard/POKET-BACK)

**App móvil (Expo / React Native)**
- Graba desde un grabador conectado por **Bluetooth LE**, desde el micrófono del teléfono o importando archivos de audio.
- **Pantallas:**
  - biblioteca de grabaciones agrupada por día, con búsqueda, favoritos y etiquetas;
  - reproductor de audio;
  - pestañas de Resumen, Transcripción, Tareas, Mapa mental y Preguntar;
  - chat sobre toda la biblioteca, con respuestas en streaming y citas que abren la grabación en el momento exacto;
  - sincronización del dispositivo con la nube, con simulador incluido;
  - papelera y ajustes.
- **Arquitectura screaming** (carpetas por dominio de negocio) con reglas de importación forzadas por ESLint, motor de sincronización (planner, ledger) y capa de adaptadores de dispositivo.
- RTK Query, refresh token *single flight* cuando la API responde 401, subida de audio en tres pasos y tests con Jest.

**Backend (NestJS + MongoDB)**
- Pipeline en segundo plano: ffmpeg normaliza y trocea el audio, OpenAI transcribe con detección de hablantes, y después se generan resumen, título, tareas y embeddings para la búsqueda semántica.
- Cola en memoria con reintentos. Los trabajos interrumpidos se reanudan al reiniciar el servidor.
- Los proveedores de IA están detrás de interfaces (SttProvider, LlmProvider, EmbeddingProvider) y se configuran por entorno. Usa un modelo barato para las tareas simples.
- JWT + Google OAuth, almacenamiento en disco local o S3 con URLs prefirmadas, email, Swagger, Docker y tests con Vitest.

### 5.3 Liga360 — gestión de torneos de fútbol amateur
Repo: [Liga360](https://github.com/SHRicard/Liga360)

- Plataforma web que conecta jugadores, organizadores y administradores.
- **Jugadores:** perfil deportivo, estadísticas ofensivas, defensivas y disciplinarias, sistema de rating, nivel y experiencia, inscripción a torneos e historial.
- **Organizadores:** creación de torneos (formato, reglas, premios, inscripción, sedes), gestión de equipos, calendario y reprogramación de partidos, dashboard financiero, reputación y métricas.
- **Administradores:** moderación (aprobaciones, baneos, suspensiones), supervisión de torneos, reportes, auditoría y métricas globales.
- **Stack:** Meteor.js, React 18, TypeScript, MongoDB, Rspack y SWC. Modo oscuro y claro. Login con Google OAuth, Mercado Pago y email. Componentes organizados con atomic design.

### 5.4 Portafolio personal (v1)
Repos: [PORTAFOLIO-BACK-V1](https://github.com/SHRicard/PORTAFOLIO-BACK-V1) · PORTAFOLIO-FRONT-V1 (en construcción)

- CMS propio para su identidad digital: sobre mí, habilidades, idiomas, pasatiempos, datos curiosos, proyectos (con galería, documentos y links a APK), experiencia, estudios, blog y contacto.
- Tiene varias "vistas" o diseños que se eligen desde un panel de administración y muestran los mismos datos.
- **Stack:** Node.js 20+, TypeScript, Express 5, MongoDB / Mongoose 9, Zod 4, JWT, bcryptjs, helmet, CORS, express-rate-limit y Cloudinary.

### 5.5 Morgana — backend con facturación
Repos: [MORGANA-BACK](https://github.com/SHRicard/MORGANA-BACK) · MOGANA-FRONT

- NestJS + MongoDB / Mongoose, sin migraciones.
- Documenta qué garantías de SQL reemplaza en Mongo y cómo:
  - claves foráneas validadas en el código;
  - numeración de facturas con contador atómico (`$inc`);
  - cobros con `findOneAndUpdate` condicionado al saldo;
  - montos con Decimal128;
  - índices únicos parciales.
- Tests de **concurrencia real** para las operaciones que involucran dinero.
- Los índices se crean de forma automática solo fuera de producción. En producción se crean a mano y en segundo plano.

### 5.6 Ojo Super (repo CUENTA-CLARA-FRONT)
- App móvil (Android / iOS) y web con Expo SDK 55, React Native 0.83 y React 19.
- Redux Toolkit + redux-persist, React Navigation, React Hook Form + Zod, React Native Paper y Google Sign-In nativo y web.
- Design system propio (atoms, molecules, organisms, templates), tema claro y oscuro, y archivos `.web.tsx` específicos para la web.

### 5.7 Otros repos
- **FACTURACION-FRONT / FACTURACION-BACK:** app de facturación (Expo + backend en TypeScript).
- **PLANTILLA-BK** (template público): backend modular con API REST, autenticación y buenas prácticas.
- **Plantillas privadas:** PLANTILLA-RN, PLANTILLA-RN-FRONT y PLANTILLA-RN-BACK.
- **Paquetes de datos en TypeScript:**
  - `chile-regiones-comunas`: regiones y comunas de Chile;
  - `countries.ts`: códigos de área de distintos países;
  - `especialidades-medicas`: especialidades y prestaciones médicas.
- **prueba-tecnica-docmovi:** prueba técnica en Meteor + TypeScript.
- **Proyectos de formación:** To-Do, calculadora de IMC, primer portfolio, e-commerce de zapatillas (2022), app de países, API de videojuegos y Rick and Morty.

---

## 6. Formación

| Institución | Programa | Período | Estado |
|---|---|---|---|
| Universidad Nacional de La Matanza | Ingeniería en Informática (desarrollo de software) | mar. 2020 – nov. 2022 | Cursada parcial, interrumpida por la pandemia. Proyectos web y backend con React, Node.js y MongoDB; estructuras de datos. |
| Henry | Bootcamp de Desarrollo Web Full Stack | mar. 2021 – dic. 2022 | Cursada parcial: priorizó una pasantía real que se convirtió en trabajo fijo. HTML5, SASS, JavaScript, React, PostgreSQL, APIs, Git, Postman; code review, Scrum y trabajo en equipo. |
| Platzi | Cursos de desarrollo web | ene. 2022 – 2025 | Certificaciones (ver abajo). |

### Certificaciones (Platzi)

| Curso | Fecha | ID de credencial |
|---|---|---|
| React.js | — | d93b3cf7-6651-4f4b-8423-b40192f4d421 |
| Practica JavaScript | — | — |
| Bootstrap | ene. 2022 | 99081c93-1b43-4290-afcd-04ee3f2ed82d |
| JavaScript | ene. 2022 | 0f40e561-f782-413a-aedf-fda421812f00 |
| Asincronismo con JavaScript | ene. 2022 | 8c5c4d86-a277-4a96-a5f9-22f220563193 |

---

## 7. Recomendaciones recibidas

- **David Aros Urquieta**, Full Stack Developer (mismo equipo, nov. 2023): lo describe como un profesional proactivo, siempre dispuesto a ayudar a sus colegas. Cuenta que fue su mentor y destaca su paciencia y claridad para enseñar, su trabajo en equipo y su disposición para asumir responsabilidades.
- **Juan Pablo Orrego Contador**, Full Stack Developer (mismo equipo, sep. 2023): destaca su facilidad para adaptarse a distintas tecnologías y que lleva los proyectos "al siguiente nivel".

**Rasgos que se repiten:** mentoría, buena disposición para ayudar, adaptabilidad y liderazgo positivo.

---

## 8. Forma de pensar y principios de trabajo

Surgen de sus publicaciones en LinkedIn y sirven como material para entrevistas.

1. **Entender el negocio antes que el código.** "Lo que más me gustó no fue el código: fue entender cómo trabaja una panadería y traducirlo en reglas."
2. **IA con criterio.** Trabaja en tres pasos: primero un plan, después ejecuta y al final audita cada línea antes de incorporarla. "Cuando algo se rompe en producción, no podés decir 'lo escribió la IA'."
3. **El valor del desarrollador cambió de eje.** Pasó de escribir código a entender el negocio, tener criterio y hacerse cargo de lo que entrega.
4. **Permisos como arquitectura.** Los roles se resuelven en un solo lugar, no pantalla por pantalla. "El front muestra; el back permite." Sumar roles no debería significar sumar `if`, sino mejorar el modelo.
5. **Casos borde primero.** En el solapamiento de fechas de la flota:
   - el último día cuenta como ocupado (rango inclusivo);
   - al editar un plan, la validación tiene que ignorar la reserva del propio plan;
   - los mensajes de error tienen que ser claros para el usuario.
6. **Las plataformas tienen reglas de negocio.** En WhatsApp Business API:
   - hay una ventana de 24 h para responder con texto libre;
   - fuera de esa ventana solo se pueden enviar plantillas aprobadas por Meta;
   - desde 2025 se factura por mensaje de plantilla, y la categoría *utility* es la más barata para avisos.
7. **Web y mobile son mundos distintos al hacer el build.** En mobile entran los SDK, minSdk/targetSdk, los flavors y schemes por entorno, la firma de la app, las tiendas y la recompilación cuando se toca algo nativo.
8. **Muchas veces el problema es de configuración y no de código.** Lo aprendió con el login de Google en React Native (Expo en el front y validación en el servidor).
9. **Seguridad con IA.** Un *skill* de IA copiado de internet hay que tratarlo como cualquier código ajeno: abrir el archivo crudo, leerlo completo y revisar los scripts línea por línea. Puede esconder caracteres invisibles o instrucciones enterradas al final.
10. **Documentar para que otros no dependan de él.** Escribe READMEs detallados y manuales de usuario.
11. **No sumar dependencias innecesarias.** Por ejemplo, resolvió métricas con CSS puro en lugar de agregar una librería de gráficos.

**Estilo personal:** prefiere trabajar con foco, sin reuniones ni ruido, y le rinden los días de lluvia con un mate al lado. Siempre está aprendiendo, sobre todo desarrollo móvil e IA aplicada.

---

## 9. Logros y datos para destacar en un CV

- Plataforma desarrollada casi en su totalidad por él (REST911), en producción con **más de 4.500 usuarios registrados**.
- Sistema de control de acceso con **más de 15 roles**.
- Migraciones **Meteor.js → React Native** y **PHP legacy → React / Node / PostgreSQL**.
- Integraciones en producción con **WhatsApp Business API** y **geolocalización en tiempo real**.
- Producto propio en producción para un cliente real (Panadería Digital) con un **manual de usuario de 113 páginas**.
- Pipeline de IA completo: transcripción, resúmenes, tareas, embeddings y chat con citas.
- Servidores **MCP con OAuth**.
- Mentor de compañeros, según sus recomendaciones.

---

## 10. Inconsistencias detectadas (para corregir)

- **Bio de GitHub:** dice "Desarrollador Web Autónomo en Docmovi", mientras que LinkedIn dice "Full Stack & Mobile Developer". Conviene usar el mismo título en los dos.
- **README de perfil de GitHub:** la sección `ls ~/projects --featured` todavía tiene texto de ejemplo ("project-name"). Hay que reemplazarlo por Panadería Digital, Pocket y Liga360.
- **README de perfil de GitHub:** el bloque `whoami` no menciona Expo, NestJS, IA ni MCP, que hoy son parte central del perfil.
- **Nombres de repos:** `MOGANA-FRONT` / `MORGANA-BACK` tienen un error de tipeo, y `CUENTA-CLARA-FRONT` contiene el proyecto "Ojo Super".
- **README de FACTURACION-FRONT:** es el de la plantilla por defecto de Expo.
- **Repos sin descripción:** POKET-FRONT/BACK, PORTAFOLIO, MORGANA, FACTURACION y CUENTA-CLARA no tienen descripción ni topics en GitHub.
