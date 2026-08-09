# 3. Specific requirements

En esta sección definimos a detalle los requerimientos específicos de nuestra aplicación móvil de finanzas personales. Para la especificación nos basamos en la plantilla de Mazo & Jaramillo[cite: 1], asegurándonos de cubrir la funcionalidad completa del sistema, la usabilidad, la parte de base de datos y las restricciones técnicas del proyecto.

---

## 3.1. Functions

A continuación se listan los requerimientos funcionales del sistema (más de 20 puntos derivados de las historias de usuario del proyecto)[cite: 1]:

* **FR01:** *WHILE* el usuario no haya iniciado sesión, *THE* aplicación móvil *SHALL* mostrar una pantalla de registro para crear una cuenta nueva con un correo y contraseña.
* **FR02:** *WHILE* el usuario ingrese datos válidos, *THE* aplicación móvil *SHALL* permitir iniciar sesión para acceder al panel principal de finanzas.
* **FR03:** *AFTER* iniciar sesión, *THE* aplicación móvil *SHALL* permitir registrar un nuevo ingreso indicando el monto, la descripción y la fecha.
* **FR04:** *AFTER* iniciar sesión, *THE* aplicación móvil *SHALL* permitir registrar un nuevo gasto indicando categoría, monto y fecha.
* **FR05:** *DURING* el uso de la pantalla principal, *THE* aplicación móvil *SHALL* calcular y mostrar en tiempo real los ingresos totales, los gastos y el saldo disponible.
* **FR06:** *IF* el usuario se equivoca al ingresar un dato, *THE* aplicación móvil *SHALL* permitir editar o eliminar los registros de ingresos o gastos.
* **FR07:** *WHILE* se agregan transacciones, *THE* aplicación móvil *SHALL* permitir clasificar los gastos por categorías (como comida, transporte u ocio) para llevar un mejor control.
* **FR08:** *AFTER* procesar los movimientos, *THE* aplicación móvil *SHALL* generar una recomendación básica de ahorro generada por inteligencia artificial según los hábitos de gasto.
* **FR09:** *WHILE* el usuario navega en la sección de ahorros, *THE* aplicación móvil *SHALL* permitir establecer una meta de ahorro y monitorear el progreso de la misma.
* **FR10:** *DURING* la visualización de estadísticas, *THE* aplicación móvil *SHALL* mostrar gráficos de gastos por categoría para interpretar mejor en qué se va el dinero.
* **FR11:** *WHILE* esté activo en la configuración, *THE* aplicación móvil *SHALL* enviar notificaciones y recordatorios diarios para incentivar el registro de gastos.
* **FR12:** *AFTER* que el usuario otorgue los permisos necesarios, *THE* aplicación móvil *SHALL* conectarse a la cuenta bancaria para importar los movimientos de forma automática.
* **FR13:** *THE* aplicación móvil *SHALL* validar que todos los campos de montos de dinero acepten únicamente números positivos.
* **FR14:** *THE* aplicación móvil *SHALL* ordenar el historial de movimientos desde el más reciente hasta el más antiguo por defecto.
* **FR15:** *THE* aplicación móvil *SHALL* incluir una opción para recuperar la contraseña mediante un correo electrónico de verificación.
* **FR16:** *THE* aplicación móvil *SHALL* permitir filtrar el historial de transacciones seleccionando un rango de fechas y categorías específicas.
* **FR17:** *THE* aplicación móvil *SHALL* actualizar el saldo disponible de manera inmediata cada vez que se añada, modifique o borre un registro.
* **FR18:** *THE* aplicación móvil *SHALL* pedir una confirmación al usuario antes de borrar permanentemente cualquier registro de ingreso o gasto.
* **FR19:** *THE* aplicación móvil *SHALL* proveer un menú de ajustes para que el usuario pueda cambiar sus datos personales y preferencias de avisos.
* **FR20:** *THE* aplicación móvil *SHALL* contar con una interfaz gráfica adaptable y responsiva para distintas pantallas de celulares.

---

## 3.2. Usability requirements

Requerimientos orientados a garantizar una buena experiencia de uso en la app móvil (mínimo 5)[cite: 1]:

* **UR01:** *THE* aplicación móvil *SHALL* permitir que un usuario registre un gasto nuevo en menos de 15 segundos desde que abre la pantalla principal.
* **UR02:** *THE* aplicación móvil *SHALL* buscar una calificación mínima de 80 puntos en la prueba de usabilidad (SUS) al ser evaluada por estudiantes.
* **UR03:** *THE* aplicación móvil *SHALL* cargar cualquiera de las pantallas principales en un tiempo menor a 2 segundos con una conexión móvil normal.
* **UR04:** *THE* aplicación móvil *SHALL* mostrar mensajes de error claros y directos cuando un formulario tenga datos incorrectos o incompletos.
* **UR05:** *THE* aplicación móvil *SHALL* soportar tamaños de texto legibles y buen contraste visual cumpliendo pautas básicas de accesibilidad móvil.

---

## 3.3. Logical database requirements

Aspectos lógicos sobre cómo se van a estructurar y guardar los datos en la base de datos (mínimo 5)[cite: 1]:

* **DB01:** *THE* base de datos *SHALL* almacenar las entidades de *Usuario*, *Ingreso*, *Gasto*, *Categoría*, *Meta de Ahorro* y *Conexión Bancaria*, relacionando al usuario de forma directa con sus registros.
* **DB02:** *THE* base de datos *SHALL* exigir restricciones de integridad para asegurar que ningún gasto o ingreso quede sin un usuario o categoría asociada.
* **DB03:** *THE* base de datos *SHALL* conservar los movimientos importados del banco de forma permanente a menos que el usuario decida borrar su cuenta o historial.
* **DB04:** *THE* base de datos *SHALL* mantener la consistencia de los datos (transacciones ACID) al momento de guardar ingresos y gastos al mismo tiempo para evitar errores en el saldo.
* **DB05:** *THE* base de datos *SHALL* utilizar índices en las llaves foráneas y fechas para que las consultas de resúmenes mensuales no tarden más de medio segundo.

---

## 3.4. Constraints

Restricciones técnicas y límites que tenemos al desarrollar el proyecto:

* **CO01:** *THE* aplicación móvil *SHALL* desarrollarse para funcionar en dispositivos móviles modernos con sistemas operativos Android e iOS.
* **CO02:** *THE* sistema *SHALL* cumplir con medidas de seguridad básicas para proteger la privacidad de los datos financieros y las contraseñas de los usuarios.
* **CO03:** *THE* funcionalidad de conexión con cuentas bancarias *SHALL* integrarse mediante estándares seguros de autenticación por tokens (tipo OAuth 2.0).
