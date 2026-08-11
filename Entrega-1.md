# Entregable 01: Proyecto de Manejo de Finanzas en App Móvil
## Nombre del Proyecto: AhorraU
### Grupo de Trabajo: Los Four
### Integrantes:
* Juan Sebastián Cortés
* Sebastián Zapata
* Camilo Guzmán
* David Ruiz

---

# 1. Introduction
## 1.1. Product perspective
El sistema es una aplicación independiente de gestión financiera personal basada en inteligencia artificial, diseñada específicamente para teléfonos inteligentes y navegadores web. Funciona como un ecosistema centralizado donde el usuario interactúa mediante una interfaz web moderna para el registro, control y análisis de sus finanzas. 

* a) System interfaces; La aplicación se conecta mediante APIs RESTful seguras con servicios externos de inteligencia artificial (Google Gemini) para el procesamiento de lenguaje natural y la generación de recomendaciones financieras automatizadas. Asimismo, se comunica con servicios de autenticación y bases de datos alojadas en la nube.  
* b) User interfaces; Interfaz gráfica web responsiva diseñada bajo los estándares de experiencia de usuario (UX/UI) mediante Figma, optimizada tanto para dispositivos móviles como para computadoras de escritorio. 
* c) Hardware interfaces; Requiere de un dispositivo con acceso a internet (Smartphone, Tablet o PC), No requiere hardware especializado ni periféricos adicionales. 
* d) Software interfaces; Se comunica con un backend desarrollado en Python (FastAPI) o Node.js (Express), conectado a un sistema de gestión de base de datos relacional o NoSQL (MySQL o Firebase). El control de código fuente se gestiona a través de GitHub. 
* e) Communications interfaces; Toda la comunicación entre el cliente (frontend), el servidor (backend) y los servicios de IA externos se realiza a través de protocolos seguros HTTPS (SSL/TLS) y transferencia de datos en formato JSON. 
* f) Memory; El cliente requiere memoria estándar de navegación web. El servidor y la base de datos requieren recursos de almacenamiento escalables en la nube acordes al volumen de registros de los estudiantes activos 
* g) Operations; El sistema está disponible 24/7 de manera automatizada. No requiere intervención de operadores humanos para su funcionamiento cotidiano, permitiendo el registro de transacciones, consultas de saldo y generación de reportes en real time. 
* h) Site adaptation requirements: Al ser una aplicación basada en la nube, no requiere adaptaciones físicas locales en los dispositivos de los usuarios, adaptándose de forma automática a la resolución de pantalla del dispositivo utilizado. 

## 1.2. Product functions
* **Gestión de ingresos y egresos:** Registro manual o automatizado de transacciones financieras categorizadas por tipo.
* **Análisis de hábitos de consumo:** Evaluación periódica del comportamiento de gasto del usuario mediante gráficos y resúmenes estadísticos.
* **Generación de reportes:** Emisión de informes periódicos sobre el estado financiero actual.
* **Recomendaciones personalizadas con IA:** Sugerencias inteligentes orientadas a la optimización de gastos y la corrección de desviaciones presupuestarias.
* **Metas de ahorro:** Creación, seguimiento y control de objetivos financieros a corto y mediano plazo.

## 1.3. User characteristics
Este sistema está dirigido principalmente a estudiantes universitarios que reúnan las siguientes características:
* **Grado de estudios:** Estudiantes de la educación superior (pregrado o posgrado) con conocimientos básicos o intermedios en el uso de herramientas tecnológicas y apps móviles.
* **Experiencia y capacidad técnica:** Usuarios digitalizados acostumbrados al uso de plataformas web y apps cotidianas, pero con nivel de experiencia heterogéneo o nulo en finanzas personales formales y contabilidad.
* **Deficiencias:** Se buscará cumplir con pautas básicas de accesibilidad visual (contrastes adecuados y tamaños de texto legibles) para asegurar su uso por personas con discapacidades visuales leves.
* **Factores influyentes:** Tienen poco tiempo debido a las cargas académicas, por lo tanto la aplicación debe tener una curva de aprendizaje mínima, rápido registro de datos y alta usabilidad.

## 1.4. Limitations
* a) Regulatory policies; Cumplimiento de normativas básicas de privacidad y protección de datos personales de los usuarios almacenados en la plataforma. 
* b) Hardware limitations (e.g., signal timing requirements); Dependencia de la disponibilidad de conexión a internet del dispositivo del usuario y de la disponibilidad de los servidores de la API de IA de terceros.  
* c) Interfaces to other applications; Dependencia funcional de las APIs externas de inteligencia artificial (Google Gemini) para la generación de recomendaciones. 
* d) Parallel operation; El sistema debe soportar el acceso concurrente de múltiples usuarios universitarios realizando consultas y registros de manera simultánea sin afectar el tiempo de respuesta. 
* e) Audit functions; Registro de logs de actividad en el servidor para el control de errores, seguridad de sesiones y depuración de fallos técnicos. 
* f) Control functions; Restricción de acceso a la información financiera mediante autenticación segura de usuarios (control de acceso basado en sesiones individuales). 
* g) Signal handshake protocols (e.g., XON-XOFF, ACK-NACK); Restricción de acceso a la información financiera mediante autenticación segura de usuarios (control de acceso basado en sesiones individuales). 
* h) Quality requirements (e.g., reliability); Alta disponibilidad, tiempos de respuesta menores a 3 segundos en operaciones comunes y alta precisión en los cálculos aritméticos de presupuestos. 
* i) Criticality of the application; Criticidad media-baja, ya que un fallo temporal en el sistema no pone en riesgo la vida humana, aunque la integridad de los datos financieros del usuario debe ser garantizada. 
* j) Safety and security considerations; Encriptación de credenciales de acceso (contraseñas mediante hashes seguros) y protección de los datos sensibles de los usuarios frente a accesos no autorizados. 
* k) Physical/mental considerations: Interfaz diseñada para evitar la fatiga visual, minimizando la sobrecarga cognitiva mediante un diseño limpio, intuitivo y respaldado por prototipos en Figma. 

---

# 2. References
* a) Sample input/output formats, descriptions of cost analysis studies, or results of user surveys; Formatos JSON estándar para la comunicación de transacciones, presupuestos estructurados y respuestas de texto plano provenientes del asistente de inteligencia artificial. 
* b) Supporting or background information that can help the readers of the SRS; Documentación oficial de FastAPI, React/Next.js, guías de diseño de interfaces en Figma y pautas de integración con Google Gemini. 
* c) A description of the problems to be solved by the software; Desconocimiento de los estudiantes universitarios sobre cómo administrar y ahorrar su dinero de manera efectiva, falta de control en los gastos y ausencia de herramientas sencillas de planificación financiera personal. 
* d) Special packaging instructions for the code and the media to meet security, export, initial loading, or other requirements. The SRS should explicitly state whether or not these information items are to be considered part of the requirements: Despliegue del código fuente en repositorios de GitHub con control de versiones estructurado y empaquetado del backend/frontend mediante contenedores o servicios en la nube seguros.

---

# 3. Specific requirements

This section defines the specific functional, usability, logical database, and constraint requirements for the personal finance mobile application, following the guidelines of the semi-structured natural language template by Mazo & Jaramillo required for the Software Requirements Specification (SRS).

## 3.0. Requirements Syntax and Template Structure
To ensure each requirement is necessary, implementation-independent, unambiguous, and verifiable, each requirement statement has been structured following the Mazo & Jaramillo template flow, using conditional triggers (*WHILE*, *AFTER*, *DURING*, *IF*), system identifiers (*THE* mobile application / database), modal verbs (*SHALL*), and unique identification codes (`FRxx`, `URxx`, `DBxx`, `COxx`).

---

## 3.1. Functions
Functional requirements describe system behaviors, inputs, and outputs processed by the mobile application. Each team must define at least 20 functional requirements.

* **FR01:** *WHILE* the user is unauthenticated, *THE* mobile application *SHALL* provide a registration interface allowing new users to sign up using a unique email address and a secure password.
* **FR02:** *WHILE* the user provides valid credentials, *THE* mobile application *SHALL* authenticate the user and grant access to their private financial dashboard.
* **FR03:** *AFTER* successful authentication, *THE* mobile application *SHALL* allow the user to record a new income indicating an amount, source description, and date.
* **FR04:** *AFTER* successful authentication, *THE* mobile application *SHALL* allow the user to record a new expense indicating category, amount, and date.
* **FR05:** *DURING* the financial overview view, *THE* mobile application *SHALL* calculate and display a summary of total incomes, total expenses, and current available balance.
* **FR06:** *IF* a transaction contains errors, *THE* mobile application *SHALL* allow the user to edit or delete existing income and expense records.
* **FR07:** *WHILE* managing transactions, *THE* mobile application *SHALL* enable users to classify their expenses by specific categories (such as food, transport, entertainment, etc.) to monitor spending habits.
* **FR08:** *AFTER* analyzing registered expenses, *THE* mobile application *SHALL* generate and provide a basic AI-driven savings recommendation based on the user's spending patterns.
* **FR09:** *WHILE* managing personal financial goals, *THE* mobile application *SHALL* allow the user to establish a savings target and track their financial progress dynamically.
* **FR10:** *DURING* data analysis, *THE* mobile application *SHALL* display visual charts of expenses grouped by category to help users interpret their consumption habits.
* **FR11:** *WHILE* configured by the user, *THE* mobile application *SHALL* send notifications or daily reminders prompting the user to log their daily expenses.
* **FR12:** *AFTER* receiving authorization credentials, *THE* mobile application *SHALL* connect to the user's external bank account to automatically import financial movements.
* **FR13:** *THE* mobile application *SHALL* validate that all monetary input fields accept exclusively positive numerical values before saving transactions.
* **FR14:** *THE* mobile application *SHALL* sort transaction history lists chronologically in descending order by default.
* **FR15:** *THE* mobile application *SHALL* provide a password recovery mechanism via registered email verification.
* **FR16:** *THE* mobile application *SHALL* allow users to filter transaction history by custom date ranges and specific categories.
* **FR17:** *THE* mobile application *SHALL* update the available balance in real time whenever an income or expense is added, edited, or deleted.
* **FR18:** *THE* mobile application *SHALL* display a confirmation alert before permanently deleting any transaction record.
* **FR19:** *THE* mobile application *SHALL* provide a settings menu allowing users to manage their profile details and notification preferences.
* **FR20:** *THE* mobile application *SHALL* render adaptable graphical user interface components for standard mobile device screen sizes.

---

## 3.2. Usability requirements
Usability requirements define measurable goals for efficacy, efficiency, and satisfaction for mobile application users. Each team must define at least 5 usability requirements.

* **UR01:** *THE* mobile application *SHALL* allow an authenticated user to complete the process of logging a new expense in 15 seconds or less, measured from the main screen action button.
* **UR02:** *THE* mobile application *SHALL* achieve a System Usability Scale (SUS) score of at least 80 points during student acceptance testing sessions.
* **UR03:** *THE* mobile application *SHALL* render all primary navigation screens in under 2 seconds under standard mobile network conditions.
* **UR04:** *THE* mobile application *SHALL* provide clear inline error messages and visual indicators for invalid form entries (such as missing categories or negative amounts) within 100ms of the submission attempt.
* **UR05:** *THE* mobile application *SHALL* support accessible text sizing and high-contrast color combinations complying with WCAG 2.1 AA accessibility standards for mobile interfaces.

---

## 3.3. Logical database requirements
Logical database requirements specify data persistence, entities, relationships, constraints, and structural integrity rules. Each team must define at least 5 logical database requirements.

* **DB01:** *THE* database *SHALL* store core entities including *User*, *Income*, *Expense*, *Category*, *SavingsGoal*, and *BankConnection*, maintaining a strict one-to-many relationship between a *User* and their respective financial records.
* **DB02:** *THE* database *SHALL* enforce referential integrity constraints requiring every *Expense* and *Income* record to be linked to a valid parent *User* ID and an existing *Category* ID.
* **DB03:** *THE* database *SHALL* guarantee data persistence for automatically imported bank movements with an indefinite retention policy unless explicitly requested for deletion by the authenticated account owner.
* **DB04:** *THE* database *SHALL* maintain transaction isolation levels (ACID compliance) during concurrent income and expense write operations to prevent race conditions in balance calculations.
* **DB05:** *THE* database *SHALL* index foreign key columns and date attributes to ensure query retrieval times for monthly summaries remain below 500 milliseconds.

---

## 3.4. Constraints
Constraints impose immutable limits and external boundaries on the software solution design.

* **CO01:** *THE* mobile application *SHALL* be developed targeting cross-platform mobile environments compatible with modern Android and iOS devices.
* **CO02:** *THE* system *SHALL* comply with data privacy regulations regarding the secure handling of personal financial records and encrypted user credentials both at rest and in transit.
* **CO03:** *THE* external bank connection feature *SHALL* rely on secure, standardized third-party financial API protocols and token-based authentication standards (OAuth 2.0).

## 4. Video

Este es el video completo de la explicación de nuestro proyecto:

[https://youtu.be/vmPG7fy-MW4](https://youtu.be/vmPG7fy-MW4)

> **Nota:** El video cuenta con la participación de todos los integrantes del equipo (**Juan Sebastián Cortés Montoya**, **Sebastián Zapata Rendón**, **Camilo** y **David Ruiz**), tiene una duración de entre 5 y 7 minutos, y en él se presenta el nombre del proyecto, el problema identificado, la solución propuesta y los 12 principales requisitos funcionales priorizados[cite: 1].

##  5.0. Reporte de Retrospectiva del Equipo

### Lo que debemos **continuar** haciendo (Buenas prácticas)
* **Comunicación fluida:** Mantener canales de diálogo constantes, directos y abiertos dentro de todo el equipo de trabajo.
* **Distribución estratégica:** Dividir y delegar las responsabilidades de los entregables de manera equitativa, aprovechando al máximo las fortalezas individuales de cada integrante.

### Lo que debemos **empezar** a hacer (Mejoras de procesos)
* **Plazos internos:** Establecer fechas límite propias para revisar a fondo los entregables antes de cargarlos formalmente al repositorio.
* **Trazabilidad técnica:** Vincular de forma sistemática y ordenada cada *commit* de Git con su respectivo *Issue* en GitHub.

### Lo que debemos **dejar** de hacer (Problemas y cuellos de botella)
* **Postergación clave:** Evitar retrasar decisiones fundamentales sobre la selección de herramientas tecnológicas o la definición de la estructura de requerimientos hasta el último momento.

## 5.1. Project Management

### Registro de Reunión Semanal

#### 1. ¿Qué hicimos la semana pasada?
* **Sebastian Zapara Rendon:** Avanzó en la estructuración de la documentación y wiki del proyecto en GitHub, y coordinó la definición inicial de la arquitectura y requerimientos del sistema.
* **Juan Sebastian Cortes Montoya:** Trabajó en la configuración inicial del repositorio, la integración de las herramientas base y la revisión de las interfaces de usuario.
* **Camilo Guzmán:** Colaboró en el análisis de los requerimientos funcionales y no funcionales, y apoyó en la redacción de las especificaciones iniciales.
* **David Ruiz:** Participó en la organización de las tareas del equipo en GitHub Projects y en la distribución equitativa de las responsabilidades del primer entregable.

#### 2. ¿Qué vamos a hacer esta semana?
* **Sebastian zapara rendon:** Consolidar los diagramas de arquitectura y asegurar la integración de los reportes de retrospectiva en la wiki.
* **Juan sebastian cortes montoya:** Gestionar los *issues* y *commits* en el repositorio de GitHub para mantener la trazabilidad del código.
* **Camilo Guzmán:** Avanzar en la redacción de los componentes detallados de la aplicación móvil y revisión cruzada de los entregables.
* **David Ruiz:** Realizar la revisión final del documento antes de su carga definitiva y verificar el cumplimiento de los plazos internos establecidos.

#### 3. ¿Hay algún obstáculo en el camino?
* **Estado actual:** El equipo no presenta bloqueos técnicos críticos en este momento. Sin embargo, se identificó la necesidad de ser más estrictos con los tiempos de revisión previa para evitar correcciones de último minuto.

---

### Reporte de Retrospectiva del Equipo

#### Lo que debemos **continuar** haciendo (Buenas prácticas)
* **Comunicación fluida:** Mantener canales de diálogo constantes, directos y abiertos dentro de todo el equipo de trabajo.
* **Distribución estratégica:** Dividir y delegar las responsabilidades de los entregables de manera equitativa, aprovechando al máximo las fortalezas individuales de cada integrante.

#### Lo que debemos **empezar** a hacer (Mejoras de procesos)
* **Plazos internos:** Establecer fechas límite propias para revisar a fondo los entregables antes de cargarlos formalmente al repositorio.
* **Trazabilidad técnica:** Vincular de forma sistemática y ordenada cada *commit* de Git con su respectivo *Issue* en GitHub.

#### Lo que debemos **dejar** de hacer (Problemas y cuellos de botella)
* **Postergación clave:** Evitar retrasar decisiones fundamentales sobre la selección de herramientas tecnológicas o la definición de la estructura de requerimientos hasta el último momento.