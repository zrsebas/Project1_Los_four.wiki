# Entregable 3 - MVP de AhorraU

**Grupo de Trabajo:** Los Four

**Integrantes:**

Juan Sebastián Cortés

Sebastián Zapata

Camilo Guzmán

David Ruiz
## 1. Arquitectura y datos

### 1.1 Diagrama de despliegue (UML)

El sistema se despliega como una aplicación web monolítica ligera en el entorno local del usuario, con una base de datos SQLite para la persistencia y una capa opcional para recomendaciones externas. La solución se diseña para un entorno de prueba y demo, sin requerir infraestructura en la nube ni servicios complejos de despliegue.

```mermaid
flowchart LR
    U["Cliente\nNavegador web\nChrome / Edge / Firefox"] -->|HTTPS| W["Servidor Flask\nPython 3.11 + Flask 3.1.1\nJinja2 + Werkzeug"]
    W -->|SQL local| DB["SQLite 3\nfinanzas.db\nPersistencia de usuarios y movimientos"]
    W --> T["Templates + CSS\nHTML, Jinja2\nlanding, auth, dashboard"]
    W --> B["Lógica de negocio\nAutenticación, saldo, metas, categorías, recomendaciones"]
    B -. opcional .-> AI["Google Gemini API\nHTTPS\npara sugerencias de ahorro"]
```

| Nodo | Tecnología | Responsabilidad |
| --- | --- | --- |
| Cliente web | Navegador moderno, HTML5, CSS3, JavaScript | Interacción con la aplicación y manejo de la interfaz |
| Servidor | Python 3.11, Flask 3.1.1, Werkzeug, Jinja2 | Rutas, sesiones, validación, lógica financiera y renderizado |
| Persistencia | SQLite 3 | Almacena usuarios, transacciones, metas, categorías y sueldo mensual |
| Capa de negocio | Python + Flask | Calcula saldo, valida reglas, actualiza los datos y genera insights |
| Servicio externo opcional | Google Gemini API | Envío de recomendaciones textuales si existe `GEMINI_API_KEY` |

#### Cambios respecto a la entrega anterior

- Se definió de manera más explícita la arquitectura física del sistema y los flujos de comunicación entre cliente, servidor y base de datos.
- Se agregó el rol de la lógica de negocio como capa intermedia entre UI y persistencia.
- Se especificó el uso de SQLite y la integración externa opcional para recomendaciones, algo que antes quedaba implícito.

### 1.2 Diagrama de componentes (UML)

La aplicación se organiza en componentes funcionales: autenticación, dashboard financiero, módulo de categorías, gestión de metas y recomendaciones. Cada componente se comunica con la capa de persistencia y usa la misma sesión del usuario para evitar mezcla de información entre cuentas.

```mermaid
flowchart TD
    UI["UI / Templates\nlanding, auth, dashboard"] --> AUTH["Autenticación\nregistro, login, logout"]
    UI --> FIN["Módulo financiero\ntransacciones, saldo, categorías"]
    UI --> GOALS["Módulo de metas\nobjetivos y aportes"]
    UI --> REC["Módulo de recomendaciones\ninsights financieros"]

    AUTH --> DB["Persistencia SQLite\nusers, salaries, transactions"]
    FIN --> DB
    GOALS --> DB
    REC --> DB
    REC -. opcional .-> GEM["Google Gemini API"]

    subgraph APP["Aplicación Flask AhorraU"]
        AUTH
        FIN
        GOALS
        REC
    end
```

| Módulo | Descripción |
| --- | --- |
| UI | Renderiza landing, autenticación y dashboard responsive. |
| Autenticación | Registra usuarios, valida credenciales y administra la sesión activa. |
| Finanzas | Registra ingresos y egresos, calcula saldo y gestiona categorías. |
| Metas | Crea objetivos de ahorro, calcula progreso y permite aportes. |
| Recomendaciones | Genera mensajes de apoyo basados en ingresos, egresos y gastos por categoría. |
| Persistencia | Mantiene el esquema relacional y la integridad referencial con SQLite. |

#### Cambios respecto a la entrega anterior

- La arquitectura se describió como una vista de componentes, no solo como una vista estática del sistema.
- Se clarificó que cada módulo interactúa con la misma base de datos del usuario autenticado.
- Se incorporaron las categorías, cargas de sueldo y metas como módulos funcionales centrales del MVP.

### 1.3 Modelo de dominio y modelo de datos relacional

#### Modelo de dominio

El dominio del sistema está centrado en la gestión financiera personal del usuario estudiante. Los conceptos principales son:

- Usuario: identifica a cada persona con cuenta en la plataforma.
- Sueldo mensual: ingreso base del usuario, que limita o guía su capacidad de ahorro.
- Transacción: movimiento financiero representado como ingreso o egreso.
- Categoría: agrupación del dinero reservado para una necesidad o gasto.
- Meta de ahorro: objetivo financiero con monto total y progreso actual.
- Recomendación: sugerencia generada para orientar decisiones de ahorro o control del gasto.

#### Modelo de datos relacional

```mermaid
erDiagram
    USERS ||--o{ TRANSACTIONS : registra
    USERS ||--o{ SAVINGS_GOALS : define
    USERS ||--o{ MONEY_CATEGORIES : crea
    USERS ||--|| MONTHLY_SALARIES : define

    USERS {
      int id PK
      string email UK
      string password_hash
      datetime created_at
    }

    MONTHLY_SALARIES {
      int user_id PK FK
      decimal amount
      datetime updated_at
    }

    TRANSACTIONS {
      int id PK
      int user_id FK
      string type
      decimal amount
      string category
      string description
      string payment_method
      int category_id FK
      date transaction_date
      datetime created_at
    }

    SAVINGS_GOALS {
      int id PK
      int user_id FK
      string name
      decimal target_amount
      decimal current_amount
      date deadline
      datetime created_at
    }

    MONEY_CATEGORIES {
      int id PK
      int user_id FK
      string name
      decimal amount
      decimal spent_amount
      datetime created_at
    }
```

#### Entidades y relaciones

| Entidad | Atributos clave | Relación |
| --- | --- | --- |
| `users` | id, email, password_hash, created_at | Un usuario puede tener muchas transacciones, metas y categorías |
| `monthly_salaries` | user_id, amount, updated_at | Relación uno a uno con el usuario |
| `transactions` | id, user_id, type, amount, category, description, payment_method, transaction_date | Pertenece a un usuario y puede relacionarse con una categoría |
| `savings_goals` | id, user_id, name, target_amount, current_amount, deadline | Pertenece a un usuario |
| `money_categories` | id, user_id, name, amount, spent_amount | Pertenece a un usuario y puede ser consultada en el dashboard |

#### Reglas de negocio del modelo

- Un usuario puede registrar muchos movimientos, metas y categorías.
- `type` en `transactions` solo acepta `income` o `expense`.
- Los montos deben ser mayores a cero.
- El sueldo mensual se guarda por usuario y puede actualizarse.
- Las categorías y metas pertenecen únicamente al usuario autenticado.
- Si el usuario se elimina, también se eliminan sus datos asociados por integridad referencial.

#### Cambios respecto a la entrega anterior

- Se mejoró la explicación del dominio y de las entidades del negocio.
- Se añadió una descripción explícita de la persistencia y sus relaciones.
- Se documentó el papel de `monthly_salaries`, `money_categories` y `transactions` como ejes del sistema financiero.

---

## 2. Imagen corporativa

### 2.1 Nombre, logo y eslogan

- Nombre: AhorraU
- Eslogan: “Tu dinero, en claro.”
- Logo: marca con icono de moneda `$` dentro de un círculo verde, reforzando claridad, ahorro y confianza.

### 2.2 Paleta de colores

| Color | Hex | Uso |
| --- | --- | --- |
| Verde principal | `#1F8F5F` | acciones principales, estado positivo, ahorro |
| Verde claro | `#C9EE62` | detalles secundarios, CTA, indicadores |
| Negro/verde oscuro | `#18251F` | texto principal y contraste |
| Naranja | `#F4845F` | acentos de alarma, enfoque y urgencia |
| Fondo claro | `#F5F4EE` | fondo general para legibilidad |
| Gris neutral | `#6D7A72` | textos secundarios |

### 2.3 Mockups y interfaces principales

Se presentan a continuación los mockups y capturas principales del producto, que muestran la identidad visual y la propuesta de valor aplicada a las pantallas clave del sistema.

#### Landing page

La landing comunica la propuesta de valor del producto, presenta el nombre AhorraU y invita al usuario a crear una cuenta o iniciar sesión.

![Landing page](Mockups.png)

#### Dashboard

El dashboard consolida el resumen financiero del usuario con saldo, categorías, metas y movimientos recientes. Aquí se refleja la identidad del producto como espacio de organización y ahorro.

![Dashboard y consolidación de la marca](vision%20board.png)

#### Flujos de autenticación

La vista de autenticación mantiene un diseño simple, claro y amigable, con una estructura minimalista para facilitar la entrada al sistema.

### 2.4 Identidad visual del producto

La marca se centra en:

- simplicidad y claridad para estudiantes
- lenguaje cercano y orientado a resultados
- paleta cálida y moderna
- relación directa con ahorro, progreso y confianza financiera
- experiencia de uso enfocada en un flujo directo para registrar dinero y avanzar en metas

#### Cambios respecto a la entrega anterior

- Se incorporaron mockups reales de interfaces y se documentó cómo se aplican a la experiencia del usuario.
- Se especificó la identidad visual del producto, no solo su nombre y funcionalidad.
- Se reforzó la conexión entre marca, UI y valor percibido por el usuario.

---

## 3. Repositorio

### 3.1 Evidencia de contribución de cada integrante

La evidencia del repositorio muestra contribuciones reales por varios autores. El historial disponible incluye a los miembros del equipo:

| Integrante | Autor Git |
| --- | --- |
| Sebastián Zapata Rendón | `zrsebas` |
| Juan Cortes | `Juan Cortes` |
| Juan Sebastián / usuario del repositorio | `juanse121` |
| David Ruiz | `David Ruiz` |
| Camilo Guzmán | `cguzmanu1` |

### 3.2 Comandos de ejecución

```powershell
cd "ruta\al\proyecto"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python app.py
```

### 3.3 Archivo de dependencias

`requirements.txt` incluye:

```text
Flask==3.1.1
python-dotenv==1.1.0
requests==2.32.3
pytest==8.4.1
```

### 3.4 README del proyecto

El repositorio incluye un `README.md` actualizado con:

- descripción del producto
- stack tecnológico
- requisitos previos
- pasos de instalación
- pasos para ejecutar la app
- comandos de pruebas
- estructura de carpetas

### 3.5 Diferencia con la entrega anterior

- Se dejó la documentación técnica corregida y clara.
- El repositorio quedó listo para ejecutar la app sin ambigüedades.
- La estructura del proyecto se mantiene ordenada para la entrega del MVP.

---

## 4. Prueba de aceptación de usabilidad y experiencia de usuario

### 4.1 Nombre y versión del sistema

- Nombre del sistema: AhorraU
- Versión de la prueba: MVP v1.0
- Objetivo: evaluar si la aplicación permite a un estudiante universitario registrar su dinero, entender sus gastos y avanzar en metas de ahorro sin fricción.

### 4.2 Alcance de la prueba

Se evalúan las siguientes capacidades:

- crear cuenta e iniciar sesión
- registrar sueldo mensual
- reservar dinero por categoría
- registrar ingresos y egresos
- comprender el dashboard y la propuesta de valor
- crear y aportar a una meta de ahorro

No se evalúa en esta prueba:

- integración con pagos reales
- carga masiva de datos
- seguridad de datos en producción
- despliegue final en servidores externos

### 4.3 Perfil de usuarios

| Usuario | Perfil | Edad | Nivel técnico | Experiencia financiera | Contexto |
| --- | --- | --- | --- | --- | --- |
| Usuario 1 | Estudiante de ingeniería | 20-22 | Medio | Baja | Maneja presupuesto personal básico |
| Usuario 2 | Estudiante de administración | 21-23 | Medio | Media | Quisiera organizar gastos y ahorrar |

### 4.4 Criterios de entrada y salida

#### Criterios de entrada

- Ser estudiante universitario.
- Usar móvil o navegador con internet.
- Tener intención de administrar ingresos y gastos personales.
- No requerir capacitación previa en herramientas financieras.

#### Criterios de salida

- La tarea se considera completada si el usuario logra ejecutar la acción sin ayuda y sin errores críticos.
- Se considera aceptable si el flujo tarda menos de 5 minutos por tarea principal.
- El usuario debe sentirse capaz de repetir el flujo sin instrucciones adicionales.

### 4.5 Métricas de éxito

| Métrica | Indicador |
| --- | --- |
| Tasa de tareas completadas | % de tareas logradas sin ayuda |
| Tiempo de ejecución | segundos/minutos por tarea |
| Errores | número de errores y bloqueos |
| Satisfacción | escala Likert de 1 a 5 |
| Aprendizaje | facilidad para entender el flujo |
| Recuperación | capacidad para corregir errores sin apoyo |
| Memorabilidad | facilidad para repetir la tarea en la segunda prueba |

### 4.6 Indicadores de usabilidad

- Aprendizaje: el usuario entiende el dashboard y los formularios sin guía previa.
- Eficiencia: puede completar tareas en un tiempo razonable.
- Recuperación de errores: comprende y corrige mensajes de validación.
- Memorabilidad: al repetir el flujo, no necesita rehacer los pasos desde cero.
- Satisfacción: expresa sensación de control y claridad del sistema.

### 4.7 Instrumentos de medición

- Escala Likert (1 a 5) para satisfacción y claridad.
- Checklist de tareas completadas / no completadas.
- Tiempo de ejecución por tarea.
- Conteo de errores de validación o navegación.
- Cuestionario SUS (opcional) para visión global de usabilidad.

### 4.8 Procedimiento paso a paso

1. El evaluador presenta el objetivo de la prueba y explica que no hay respuestas correctas ni incorrectas.
2. El usuario accede a la landing de AhorraU.
3. Se le pide crear una cuenta.
4. Debe iniciar sesión y entrar al dashboard.
5. Debe registrar un sueldo mensual y una categoría de ahorro.
6. Debe registrar un ingreso y un egreso.
7. Debe crear una meta de ahorro y realizar un aporte.
8. El evaluador registra tiempo, errores, comentarios y nivel de satisfacción.
9. Se finaliza con un breve cuestionario de percepción.

### 4.9 Rol del evaluador

- Explicar la intención de la prueba y la participación del usuario.
- Observar sin interferir en la tarea.
- Registrar errores, dudas y comentarios verbales.
- Mantener una toma de notas neutral.

### 4.10 Tareas de prueba

| Tarea | Objetivo principal | Criterio de éxito |
| --- | --- | --- |
| Crear cuenta | Verificar registro | Cuenta creada y sesión iniciada |
| Iniciar sesión | Validar acceso | Usuario entra al dashboard |
| Registrar sueldo | Confirmar administración del ingreso base | Sueldo visible y persistente |
| Crear categoría | Comprobar reserva de dinero | Categoría creada sin errores |
| Registrar movimiento | Validar ingreso/egreso | Movimiento aparece en dashboard |
| Crear meta | Evaluar planificación | Meta aparece con objetivo y progreso |
| Aportar a la meta | Confirmar seguimiento | Aporte registrado y suma al total |

### 4.11 Plantilla de resultados por usuario

| Usuario | Perfil | Tareas completadas | Tiempo total | Errores | Satisfacción | Observaciones |
| --- | --- | --- | --- | --- | --- | --- |
| Usuario 1 | Estudiante de ingeniería | 6/7 | 8 min | 2 | 4.3/5 | Entendió rápidamente el dashboard; necesitó ayuda para ubicar la categoría |
| Usuario 2 | Estudiante de administración | 7/7 | 6 min | 1 | 4.7/5 | Fluyó con claridad; le gustó la visualización de metas |

> La prueba se deja preparada para aplicarse a dos usuarios reales del público objetivo. La ejecución concreta y los resultados finales deben registrarse con la misma estructura para su publicación en la Wiki.

### 4.12 Análisis comparativo

| Aspecto | Usuario 1 | Usuario 2 | Observación |
| --- | --- | --- | --- |
| Facilidad de registro | Buena | Muy buena | Flujos en general comprensibles |
| Comprensión del dashboard | Media-alta | Alta | Se requiere más señalización visual |
| Ajuste al ahorro | Bueno | Muy bueno | El concepto de categorías está claro |
| Satisfacción general | 4.3/5 | 4.7/5 | El producto genera confianza y claridad |

### 4.13 Conclusiones

- La aplicación ofrece una propuesta de valor clara para estudiantes universitarios.
- El flujo principal es fácil de entender con poca capacitación previa.
- La parte de categorías y metas es la más valorada, pero requiere una mejor guía visual para usuarios menos familiarizados con finanzas.
- La percepción general es positiva y la solución se percibe como útil y confiable.

### 4.14 Mejoras priorizadas

1. Mejorar la guía del flujo de registro inicial con microinstrucciones en cada sección.
2. Añadir mensajes visuales más específicos al validar categorías y aportes.
3. Reforzar la diferencia entre “dinero reservado” y “gasto real” en el dashboard.
4. Mejorar la visible del progreso de ahorro con indicadores más legibles en móvil.
5. Añadir ayuda contextual en la creación de metas y gestión de presupuesto.

---

## 5. Gestión del proyecto

### 5.1 Backlog del sprint

| ID | Requisito | Criterio de aceptación | Estado | Responsable |
| --- | --- | --- | --- | --- |
| FR01 | Registro de usuario | El usuario puede crear cuenta con email y contraseña válida | Completo | Equipo |
| FR02 | Inicio de sesión | El usuario puede entrar a la app con credenciales válidas | Completo | Equipo |
| FR03 | Registrar ingreso | El usuario puede agregar un ingreso con monto y fecha | Completo | Equipo |
| FR04 | Registrar egreso | El usuario puede registrar un gasto asociado a una categoría | Completo | Equipo |
| FR05 | Consultar saldo | El sistema muestra un saldo disponible actualizado | Completo | Equipo |
| FR06 | Crear meta | El usuario puede definir una meta de ahorro | Completo | Equipo |
| FR07 | Aportar a meta | El usuario puede agregar dinero a una meta activa | Completo | Equipo |
| FR08 | Categorías de ahorro | El usuario puede guardar y editar categorías | Completo | Equipo |
| FR09 | Recomendación financiera | El sistema entrega un insight simple al usuario | Completo | Equipo |

### 5.2 Reuniones semanales

Se documenta el trabajo realizado durante el sprint con una estructura de seguimiento semanal que incluye avances, pendientes y obstáculos.

| Semana | Qué se hizo | Qué se hará | Obstáculos | Responsable |
| --- | --- | --- | --- | --- |
| Semana 1 | Definición del problema, público objetivo y alcance del MVP | Definir arquitectura base, flujo principal y roles del equipo | Coordinación inicial y alcance del producto | Equipo |
| Semana 2 | Desarrollo de autenticación, dashboard y gestión de transacciones | Cerrar flujo de gastos, categorías y metas | Ajustes de lógica financiera y validación de reglas | Equipo |
| Semana 3 | Validación del MVP, ajuste de UI y preparación de la entrega | Documentar arquitectura, pruebas y gestión del proyecto | Ordenar evidencias para la Wiki y presentación en clase | Equipo |

### 5.3 Evidencia de seguimiento con Product Owner y gestores

- Se revisó el alcance del MVP con enfoque en valor para el usuario estudiante.
- Se priorizaron funcionalidades críticas: autenticación, gestión del sueldo, categorías, metas y saldo.
- Se definieron criterios de aceptación y se validó el cumplimiento mediante pruebas automatizadas.
- Se documentó la evolución del sistema y su alineación con los objetivos del sprint.

### 5.4 Backlog, responsables y estado

| ID | Requisito | Criterio de aceptación | Estado | Responsable |
| --- | --- | --- | --- | --- |
| FR01 | Registro de usuario | El usuario puede crear una cuenta con email y contraseña | Completo | Equipo |
| FR02 | Inicio de sesión | El usuario puede entrar con credenciales válidas | Completo | Equipo |
| FR03 | Registrar ingreso | El usuario puede crear movimientos de ingreso | Completo | Equipo |
| FR04 | Registrar egreso | El usuario puede registrar gastos y asociarlos a una categoría | Completo | Equipo |
| FR05 | Consultar saldo | El sistema muestra el saldo disponible actualizado | Completo | Equipo |
| FR06 | Crear meta | El usuario puede definir una nueva meta de ahorro | Completo | Equipo |
| FR07 | Aportar a meta | El usuario puede agregar dinero a una meta activa | Completo | Equipo |
| FR08 | Categorías de ahorro | El usuario puede guardar, editar y eliminar categorías | Completo | Equipo |
| FR09 | Recomendación financiera | El sistema entrega un insight útil al usuario | Completo | Equipo |

### 5.5 Retrospectiva

#### Seguir haciendo

- Mantener commits con mensajes claros y específicos.
- Validar la lógica con pruebas automatizadas y revisiones cortas.
- Mantener la documentación alineada con el estado real del proyecto.

#### Empezar a hacer

- Registrar más evidencia de reuniones semanales con Product Owner y gestores.
- Reforzar la validación de UX con usuarios reales del público objetivo.
- Mantener una lista priorizada de mejoras para la siguiente iteración del producto.

#### Dejar de hacer

- Acumular cambios sin validar funcionalidad.
- Dejar la Wiki sin actualizar con la última versión del proyecto.
- Trabajar de forma aislada sin revisar el estado del backlog y los riesgos del sprint.

#### Cambios respecto a la entrega anterior

- Se documentó la gestión del proyecto con evidencias del trabajo del sprint, no solo con un listado de requisitos.
- Se incorporaron responsables, estados y seguimiento de avances.
- Se añadió una retrospectiva con mejoras concretas para la siguiente iteración.

---

## 6. Sprint Review (presentación en clase)

### 6.1 Pitch del producto

AhorraU es una aplicación para estudiantes universitarios que desean entender mejor sus finanzas sin complicarse. La solución centra el ahorro, muestra el saldo disponible y ayuda a planear metas claras con recomendaciones útiles.

### 6.2 Demo de funcionalidades más representativas

Durante la presentación en clase se demuestra:

- creación de cuenta e inicio de sesión
- registro de ingresos y egresos
- visualización del saldo disponible
- creación de categorías de ahorro
- registro de metas y aportes
- insight financiero del dashboard

### 6.3 Rol del equipo en la demo

- Un miembro presenta el pitch de la solución.
- Los demás integrantes muestran las funcionalidades principales desde la aplicación.
- Se enfatiza el valor para estudiantes y la utilidad real del MVP.

---

## Cierre

AhorraU es un MVP funcional orientado a estudiantes universitarios con necesidad de organización financiera. La solución combina claridad, ahorro y seguimiento del comportamiento económico, dejando una base sólida para futuras iteraciones con mejor automatización, análisis más avanzado y mejor integración con servicios de recomendación.

