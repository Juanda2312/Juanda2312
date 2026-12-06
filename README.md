<div align="center">

# Hi, I'm Juan David Tapiero Montoya 👋
### Systems and Computer Engineering Student · Junior Full Stack & Mobile Developer

Studying Systems and Computer Engineering at **Universidad del Quindío** · Armenia, Colombia 🇨🇴

I build web backends with **Spring Boot**, frontends with **Angular** and **React**, and mobile apps with **Flutter**.
I enjoy turning data-structure theory into real, working products.

[![Portfolio](https://img.shields.io/badge/Portfolio-3FB950?style=for-the-badge&logo=githubpages&logoColor=white)](https://juanda2312.github.io/portafolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-david-tapiero-montoya-4834b02b3)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:juandavidtapiero8@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Juanda2312)

</div>

<details>
<summary><b>🇨🇴 Leer en español</b></summary>

<br>

### Hola, soy Juan David 👋
Estudiante de **Ingeniería de Sistemas y Computación** en la **Universidad del Quindío** (Armenia, Colombia) y desarrollador junior full stack y móvil. Construyo backends con **Spring Boot**, frontends con **Angular** y **React**, y apps móviles con **Flutter**. Me gusta convertir la teoría de estructuras de datos en productos reales que funcionan.

🌐 **Mira mi portafolio:** [juanda2312.github.io/portafolio](https://juanda2312.github.io/portafolio/)

#### 🎮 [E-Commerce Marketplace Gamer](https://github.com/ShanT237/EcommerceProductosGamer) — Marketplace Multi-Vendedor Full Stack
Un marketplace multi-vendedor de productos gaming (periféricos, mobiliario de setup, juegos físicos, licencias digitales y combos), desarrollado para *Programación Avanzada / Ingeniería de Software* en la Universidad del Quindío con **Domain-Driven Design** y **Clean Architecture**. Proyecto en equipo con [Santiago Torres](https://github.com/ShanT237) y [José Bedoya](https://github.com/thelegendsxv), ya con frontend en Angular y desplegado en producción.

🔗 **[Probar la demo en vivo](https://ecommerce-productos-gamer.vercel.app/)** · [API y Swagger](https://gamerzone-backend-2tlc.onrender.com/swagger-ui.html)
<sub>El backend corre en el plan gratuito de Render: si estaba inactivo, la primera carga puede tardar un poco.</sub>

- **Modelo de dominio rico:** raíces de agregado (`Producto`, `Compra`, `Cupon`, `ConversacionChat`), objetos de valor como `record` de Java y constructores privados con métodos de fábrica que protegen las invariantes (stock nunca negativo, reembolso dentro de 48 h, una reseña por compra, productos exclusivos, preventas)
- **72 casos de uso** de compras y checkout, catálogo, combos, reseñas y puntos, wishlist y notificaciones, cuentas y reportes, chat e IA
- **Carrito y pedidos atómicos:** el carrito se paga como un pedido de todo o nada, con cupones de un solo uso por comprador y reglas validadas antes de descontar stock
- **Seguridad:** Spring Security con JWT (roles `COMPRADOR` / `VENDEDOR`), contraseñas con BCrypt, identidad siempre tomada del token y recuperación de contraseña por correo con enlaces de un solo uso (solo se guarda el hash del token)
- **Chat en vivo comprador–vendedor** con Server-Sent Events: mensajes idempotentes, confirmación de lectura y reconexión con historial paginado por cursor
- **Asistente de IA** (OpenRouter) para compradores y vendedores; la clave vive en el backend y al modelo no viaja ningún dato personal
- **API REST de 88 endpoints** documentada con Swagger, con búsqueda paginada de catálogo, reportes resueltos en la base de datos, imágenes en Cloudinary y correos con Brevo
- **Frontend en Angular 21** (componentes standalone, signals y formularios reactivos) con pantallas por rol protegidas con guards
- **Desplegado en producción:** Vercel (frontend), Render (backend) y Aiven (MariaDB gestionada)
- **Pruebas:** repositorios con `@DataJpaTest`, endpoints con seguridad (401 / 403 / 201), pruebas de integración de punta a punta con `MockMvc` y pruebas del frontend con Vitest

#### 🏢 [PropTech](https://github.com/Juanda2312/PropTech) — Plataforma Inteligente de Gestión Inmobiliaria
Un sistema full stack que va más allá del CRUD: gestiona inmuebles, clientes, asesores, visitas y operaciones, y analiza el comportamiento comercial. Sus colecciones principales (tabla hash, árbol AVL, grafo, pila, colas y lista enlazada) son **implementaciones propias, sin `java.util`**.

🔗 **[Probar la demo en vivo](https://prop-tech-lake.vercel.app)** · [API y Swagger](https://proptech-api-3ebi.onrender.com/swagger-ui/index.html)
<sub>El backend corre en un plan gratuito: si estaba inactivo, la primera carga puede tardar cerca de 1 minuto.</sub>

- **Arquitectura en capas:** frontend en Angular 17 + API REST con Spring Boot 3 (Java 21), documentada con Swagger UI
- **Desplegado en producción:** frontend en **Vercel** y backend empaquetado con **Docker** en **Render**, con CORS restringido y configuración por variables de entorno
- **Estructuras de datos con propósito:** AVL para precios y rankings, grafo + BFS para relaciones cliente–inmueble, pila para deshacer, colas FIFO y de prioridad para visitas y alertas
- **Motor de recomendaciones** con puntaje de 0 a 100, alertas automáticas y detección de comportamientos inusuales
- **PropBot:** asistente con IA (LLM vía OpenRouter) con datos en vivo; las peticiones pasan por el backend, que mantiene la clave fuera del navegador y limita el modelo y los tokens
- **Dos roles:** panel de administración y portal del cliente, con persistencia en JSON

#### 🛒 [ListaMercado](https://github.com/Juanda2312/ListaMercado) — App Offline para Organizar el Mercado
Una app Android 100% offline para organizar las compras: gestiona productos y supermercados, arma la lista con totales por supermercado y controla un presupuesto con el saldo restante.

- Búsqueda inteligente (sin distinguir mayúsculas ni tildes) y filtro por supermercado
- Dos vistas: **plana** y **por supermercado**, con tachado sincronizado
- Deslizar para quitar ítems con opción de deshacer, y presupuesto opcional (saldo en verde/rojo)
- APK de release firmado, sin permiso de internet y con datos guardados localmente
- **Descarga directa:** [`ListaMercado.apk`](https://github.com/Juanda2312/ListaMercado/releases/latest) para instalarla en Android (no está en Google Play)

#### 📦 [Sistema de Gestión de Proveedores y Productos](https://github.com/Juanda2312/relational-inventory-db) — Proyecto de Bases de Datos
Proyecto final de *Bases de Datos I* en la Universidad del Quindío: una aplicación de escritorio que registra qué proveedores pueden suministrar qué productos, hecha **sin frameworks** (biblioteca estándar de Python y librerías puntuales) sobre una base de datos relacional normalizada (SQL Server en el proyecto original, SQLite en la demo ejecutable). Proyecto en equipo con [Santiago Torres](https://github.com/ShanT237) y [José Bedoya](https://github.com/thelegendsxv).

- **Diseño relacional:** 9 tablas normalizadas, diagrama entidad-relación, diagrama relacional y diccionario de datos; la relación muchos a muchos proveedor–producto se resuelve con una tabla intermedia (precio y días de entrega)
- **SQL avanzado:** consultas `JOIN` de varias tablas y subconsultas, todas parametrizadas para evitar inyección SQL
- **Acceso por roles:** un administrador, usuarios tradicionales (CRUD completo) y esporádicos (solo consulta), con contraseñas cifradas con PBKDF2 y bitácora de entradas y salidas
- **Reportes en PDF** con filtros elegidos por el usuario, generados con `reportlab`
- **Arquitectura en tres capas** (presentación, lógica y datos) y despliegue de SQL Server con Docker
- **Demo ejecutable para Windows, Linux y macOS:** [descarga el archivo de tu sistema](https://github.com/Juanda2312/relational-inventory-db/releases/latest) y ábrelo sin instalar nada (versión con SQLite; el proyecto original con SQL Server está en [ShanT237/relational-inventory-db](https://github.com/ShanT237/relational-inventory-db))

#### 🧭 [DevQuest](https://github.com/Juanda2312/DevQuest) — Simulador de Decisiones de Desarrollo
Simulador web para practicar decisiones de desarrollo en tres misiones: revisar pull requests (CazaBugs), comparar alternativas de despliegue (Deploy) y organizar un sprint. La demo funciona sin crear cuenta; los motores deterministas conservan la evidencia y los resultados, mientras la IA aporta sugerencias opcionales.

🔗 **[Abrir DevQuest](https://juanda2312.github.io/DevQuest/)** · [Video de presentación](https://youtu.be/e9owaOAJjOc)

- **CazaBugs:** revisa pull requests con autor, checks de CI y diff; permite señalar hasta tres líneas, contrastar la opinión de IA y aprobar o pedir cambios. Los tests ocultos determinan el resultado.
- **Deploy:** compara tres variantes A/B/C con etiquetas aleatorias y decide cuál integrar o corregir; los tests ocultos pueden activar un incidente y un post-mortem con evidencia.
- **Liderazgo de Sprint:** asigna tres tareas a tres perfiles, simula el sprint y compara las seis permutaciones posibles; puedes consultar, aplicar o ignorar la sugerencia de IA.
- **Decisiones con evidencia:** la IA no ejecuta el código de los tickets ni decide puntuaciones, merges o resultados; los modos comparten el perfil de la sesión y pueden iniciarse en cualquier orden.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat&logo=cloudflare&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-7E57C2?style=flat)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat&logo=githubpages&logoColor=white)

#### 🎱 [Bingo LAN](https://github.com/Juanda2312/bingo_lan) — Bingo por Red Local para Android y Windows
App de bingo hecha con Flutter para Android y Windows. Puedes dirigir el sorteo desde un equipo, jugar conectado a un locutor por red local o usar cartones sin conexión. Cada jugador prepara sus propios cartones.

🔗 **[Descargar para Android o Windows](https://github.com/Juanda2312/bingo_lan/releases/tag/v1.0.0)**

- **Control del locutor:** saca los números al azar, activa opcionalmente la voz y comparte la dirección IP:puerto de la partida.
- **Partida con locutor:** cada jugador prepara de 1 a 6 cartones; los números recibidos se marcan automáticamente, y también se pueden marcar o desmarcar manualmente.
- **Conexión LAN:** busca automáticamente al locutor en la red local o permite conectarse escribiendo su dirección IP; los números se sincronizan en tiempo real.
- **Modo sin conexión:** crea y marca cartones sin locutor, internet ni red local; la pantalla permanece encendida durante la partida.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat&logo=windows&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-0082FC?style=flat)
![UDP](https://img.shields.io/badge/UDP-6F42C1?style=flat)

*Más abajo encuentras el stack tecnológico, certificaciones y estadísticas.*

</details>

---

## 🌐 Portfolio

My personal portfolio (bilingual ES/EN, plain HTML, CSS and JavaScript): **[juanda2312.github.io/portafolio](https://juanda2312.github.io/portafolio/)**

---

## 🚀 Featured Projects

### 🎮 [E-Commerce Marketplace Gamer](https://github.com/ShanT237/EcommerceProductosGamer) — Full Stack Multi-Vendor Marketplace
A multi-vendor marketplace for gaming products (peripherals, setup furniture, physical games, digital licenses and combos), built for *Advanced Programming / Software Engineering* at Universidad del Quindío with **Domain-Driven Design** and **Clean Architecture**. Team project with [Santiago Torres](https://github.com/ShanT237) and [José Bedoya](https://github.com/thelegendsxv), now with an Angular frontend and deployed to production.

[![Live demo](https://img.shields.io/badge/Live_demo-Vercel-000000?style=flat&logo=vercel&logoColor=white)](https://ecommerce-productos-gamer.vercel.app/)
[![API](https://img.shields.io/badge/API_docs-Swagger-85EA2D?style=flat&logo=swagger&logoColor=black)](https://gamerzone-backend-2tlc.onrender.com/swagger-ui.html)

> The backend runs on Render's free tier, so the first request after inactivity can take a while.

- **Rich domain model:** aggregate roots (`Producto`, `Compra`, `Cupon`, `ConversacionChat`), value objects as Java records, private constructors with factory methods that enforce business invariants (stock never negative, refunds within 48 h, one review per purchase, exclusive products, pre-sales)
- **72 use cases** across purchases and checkout, catalog, combos, reviews and loyalty points, wishlists and notifications, accounts, reports, chat and AI
- **Cart and atomic orders:** the cart is paid as a single all-or-nothing order, with one-use-per-buyer coupons and every rule validated before stock is touched
- **Security:** Spring Security with JWT (role-based `COMPRADOR` / `VENDEDOR`), BCrypt-hashed passwords, user identity always taken from the token, and email password recovery with one-time links (only the token hash is stored)
- **Live buyer–seller chat** over Server-Sent Events: idempotent messages, read receipts and reconnection with cursor-paginated history
- **AI assistant** (OpenRouter) for buyers and sellers; the API key stays on the backend and no personal data is sent to the model
- **REST API with 88 endpoints** documented with Swagger, with paginated catalog search, reports resolved in the database, image uploads to Cloudinary and emails through Brevo
- **Angular 21 frontend** (standalone components, signals and reactive forms) with role-based screens protected by guards
- **Deployed to production:** Vercel (frontend), Render (backend) and Aiven (managed MariaDB)
- **Testing:** `@DataJpaTest` repository tests, secured endpoint tests (401 / 403 / 201), end-to-end integration tests with `MockMvc`, and frontend tests with Vitest

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat&logo=spring-boot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular_21-DD0031?style=flat&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat&logo=gradle&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)
![DDD](https://img.shields.io/badge/DDD_+_Clean_Architecture-7B2CBF?style=flat)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=white)
![Aiven](https://img.shields.io/badge/Aiven-FF3554?style=flat&logo=aiven&logoColor=white)

---

### 🏢 [PropTech](https://github.com/Juanda2312/PropTech) — Smart Real Estate Management Platform
A full stack real estate system that goes beyond CRUD: it manages properties, clients, advisors, visits and deals, and analyzes commercial behavior. Its core collections (hash table, AVL tree, graph, stack, queues, linked list) are **custom implementations, without `java.util`**.

[![Live demo](https://img.shields.io/badge/Live_demo-Vercel-000000?style=flat&logo=vercel&logoColor=white)](https://prop-tech-lake.vercel.app)
[![API](https://img.shields.io/badge/API_docs-Swagger-85EA2D?style=flat&logo=swagger&logoColor=black)](https://proptech-api-3ebi.onrender.com/swagger-ui/index.html)

> The backend runs on a free tier, so the first request after inactivity can take about a minute.

- **Layered architecture:** Angular 17 frontend + Spring Boot 3 REST API (Java 21), documented with Swagger UI
- **Deployed to production:** frontend on **Vercel**, Dockerized backend on **Render**, with restricted CORS and environment-based configuration
- **Data structures with a purpose:** AVL tree for price/ranking queries, graph + BFS for client–property relations, stack for undo, FIFO and priority queues for visits and alerts
- **Recommendation engine** that scores properties from 0 to 100 against each client's profile, plus automatic alerts and unusual-behavior detection
- **PropBot:** AI assistant (LLM via OpenRouter) that answers with live platform data; requests go through the backend, which keeps the API key out of the browser and caps the model and token usage
- **Two roles:** admin dashboard and client portal (favorites, history, interactions, recommendations), with JSON persistence between runs

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=spring-boot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular_17-DD0031?style=flat&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=white)

---

### 🛒 [ListaMercado](https://github.com/Juanda2312/ListaMercado) — Offline Grocery Shopping App
A 100% offline Android app to organize grocery shopping: manage products and supermarkets, build a shopping list with totals per supermarket, and track a budget with the remaining balance.

- Smart search (case and accent insensitive) and filtering by supermarket
- Two list views: **flat list** and **by supermarket**, with strike-through sync between them
- Swipe to remove items with undo, and an optional budget (remaining shown in green/red)
- Signed release APK, no internet permission, all data stored locally
- **Direct download:** [`ListaMercado.apk`](https://github.com/Juanda2312/ListaMercado/releases/latest) to install on Android (not on Google Play)

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![Provider](https://img.shields.io/badge/State-Provider-5C2D91?style=flat)

---

### 📦 [Suppliers & Products Management System](https://github.com/Juanda2312/relational-inventory-db) — Relational Database Project
Final project for *Databases I* at Universidad del Quindío: a desktop application that tracks which suppliers can provide which products, built **without frameworks** (Python standard library plus targeted libraries) on top of a normalized relational database (SQL Server in the original project, SQLite in the downloadable demo). Team project with [Santiago Torres](https://github.com/ShanT237) and [José Bedoya](https://github.com/thelegendsxv).

- **Relational design:** 9 normalized tables, ER diagram, relational diagram and data dictionary; the many-to-many supplier–product relation is resolved with a junction table (price and delivery days)
- **Advanced SQL:** multi-table `JOIN` queries and subqueries (e.g. suppliers priced above average, products with no supplier), all parameterized to prevent SQL injection
- **Role-based access:** one administrator, traditional users (full CRUD) and occasional users (read-only), with PBKDF2-hashed passwords and a login/logout audit log
- **PDF reports** with user-selected filters, generated with `reportlab`
- **Three-layer architecture** (presentation, business logic, data access) and a Docker-based setup for SQL Server
- **Executable demo for Windows, Linux and macOS:** [download the file for your system](https://github.com/Juanda2312/relational-inventory-db/releases/latest) and open it with no installation (SQLite version; the original SQL Server project lives at [ShanT237/relational-inventory-db](https://github.com/ShanT237/relational-inventory-db))

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI-3776AB?style=flat)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)

---

### 🧭 [DevQuest](https://github.com/Juanda2312/DevQuest) — Development Decision Simulator
A web-based simulator for practicing software development decisions through three missions: reviewing pull requests (CazaBugs), comparing deployment options (Deploy), and leading a sprint. The demo requires no account; deterministic engines preserve the evidence and outcomes while AI provides optional suggestions.

[![Live demo](https://img.shields.io/badge/Play_DevQuest-GitHub_Pages-222222?style=flat&logo=githubpages&logoColor=white)](https://juanda2312.github.io/DevQuest/)
[![Presentation video](https://img.shields.io/badge/Presentation-YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/e9owaOAJjOc)

- **CazaBugs:** review pull requests with the author, CI checks and a diff; mark up to three lines, weigh the AI opinion and approve or request changes. Hidden tests determine the outcome.
- **Deploy:** compare three randomly relabeled A/B/C variants and choose one to merge or correct; hidden tests can trigger an incident and an evidence-based post-mortem.
- **Sprint Leadership:** assign three tasks to three profiles, simulate the sprint and compare all six permutations; the AI suggestion can be reviewed, accepted or ignored.
- **Evidence-based decisions:** AI does not execute ticket code or determine scores, merges or outcomes; the missions share a session profile and can be started in any order.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat&logo=cloudflare&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-7E57C2?style=flat)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat&logo=githubpages&logoColor=white)

---

### 🎱 [Bingo LAN](https://github.com/Juanda2312/bingo_lan) — Local Network Bingo for Android and Windows
A Flutter bingo app for Android and Windows. Host a draw from one device, play with a caller over a local network, or use bingo cards offline. Each player creates their own cards.

[![Download Android or Windows](https://img.shields.io/badge/Download-Android_or_Windows-3DDC84?style=flat&logo=android&logoColor=white)](https://github.com/Juanda2312/bingo_lan/releases/tag/v1.0.0)

- **Caller controls:** draw numbers at random, optionally announce them by voice and share the game's IP:port address.
- **Play with a caller:** each player creates 1 to 6 cards; called numbers are marked automatically, and cards can also be marked or unmarked manually.
- **LAN connection:** discover the caller automatically on the local network or connect by IP; called numbers are synchronized in real time.
- **Offline mode:** create and mark cards without a caller, internet or local network; the screen stays on during the game.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat&logo=windows&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-0082FC?style=flat)
![UDP](https://img.shields.io/badge/UDP-6F42C1?style=flat)

---

## 🛠️ Tech Stack

**Languages**
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![Elixir](https://img.shields.io/badge/Elixir-4B275F?style=flat&logo=elixir&logoColor=white)

**Backend**
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=spring-boot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat&logo=gradle&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-009688?style=flat)

**Frontend & Mobile**
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)

**Platforms**
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat&logo=windows&logoColor=white)

**Databases**
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)

**DevOps, Cloud & Tools**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=flat&logo=androidstudio&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=white)
![Aiven](https://img.shields.io/badge/Aiven-FF3554?style=flat&logo=aiven&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat&logo=cloudinary&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat&logo=cloudflare&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat&logo=githubpages&logoColor=white)

**Services & Protocols**
![OpenRouter](https://img.shields.io/badge/OpenRouter-7E57C2?style=flat)
![WebSocket](https://img.shields.io/badge/WebSocket-0082FC?style=flat)
![UDP](https://img.shields.io/badge/UDP-6F42C1?style=flat)

**Concepts**
Data Structures & Algorithms · REST API Design · DDD & Clean Architecture · JWT Security · Real-time Messaging (SSE) · AI Assistant Integration · Unit & Integration Testing · OOP · Relational Databases

---

## 📚 Certifications

- 🏆 **Full Stack Empresarial con Spring Boot y Angular** — Dev Senior Code (2025)
- 🏆 **SQL: Curso completo de Bases de Datos** — Udemy (2025)

---

## 📈 GitHub Stats

<div align="center">

[![](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Juanda2312&theme=tokyonight)](https://github.com/Juanda2312)
[![](https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Juanda2312&theme=tokyonight)](https://github.com/Juanda2312)

![GitHub Streak](https://streak-stats.demolab.com?user=Juanda2312&theme=tokyonight&hide_border=true)

</div>

---

## 🌐 Languages

- 🇨🇴 Spanish — Native
- 🇺🇸 English — B2

---

<div align="center">

⭐ Thanks for stopping by! Feel free to check my repos or reach out.

</div>
