**Nombre del Proyecto:** AhorraU

**Grupo de Trabajo:** Los Four

**Integrantes:**

Juan Sebastián Cortés

Sebastián Zapata

Camilo Guzmán

David Ruiz

**Especificación de Requisitos de Software (SRS) - AhorraU**

**1. Introducción**

* Propósito: Este documento define los requisitos funcionales y no funcionales para AhorraU, una aplicación web orientada a la gestión de finanzas personales diseñada para brindar claridad sobre el dinero disponible, gastos y metas.

* Alcance: El sistema permitirá a los usuarios gestionar un sueldo mensual, categorizar su dinero, registrar transacciones (ingresos y egresos) y establecer metas de ahorro mediante una interfaz web responsive.

**2. Requisitos Funcionales (RF)**

* RF-01 Gestión de Usuarios: El sistema debe permitir el registro de nuevos usuarios mediante un correo electrónico y contraseña, así como el inicio de sesión para cuentas existentes.

* RF-02 Configuración de Sueldo: El sistema debe permitir al usuario ingresar, guardar y eliminar su sueldo mensual base. La eliminación del sueldo reiniciará los datos financieros del usuario a cero.

* RF-03 Gestión de Categorías: El sistema debe permitir crear categorías personalizadas asignando un nombre y un monto reservado. El sistema debe bloquear la creación de categorías con nombres duplicados.

* RF-04 Registro de Transacciones: El sistema debe permitir registrar ingresos y egresos, especificando monto, categoría, tipo de pago, fecha y descripción.

* RF-05 Actualización de Saldos: Al registrar un egreso asociado a una categoría, el sistema debe disminuir automáticamente el dinero disponible de esa categoría y del saldo general.

* RF-06 Metas de Ahorro: El sistema debe permitir crear metas de ahorro con un monto objetivo y fecha límite. Los aportes a estas metas se registrarán como gastos, reduciendo el saldo disponible del usuario.

* RF-07 Sistema de Alertas: El sistema debe emitir una alerta y bloquear la transacción si el monto asignado a una categoría o a una meta supera el sueldo mensual disponible.

**3. Requisitos No Funcionales (RNF)**

* RNF-01 Arquitectura: El sistema debe implementarse usando el microframework Flask (Python 3) en el backend y plantillas Jinja2 para la renderización de HTML.

* RNF-02 Persistencia de Datos: La información debe almacenarse en una base de datos relacional SQLite alojada en el mismo servidor.

* RNF-03 Seguridad: Las contraseñas de los usuarios deben ser almacenadas de forma segura utilizando hashes generados mediante la librería Werkzeug. Toda la comunicación cliente-servidor debe realizarse sobre HTTPS.

**Diagrama de componentes**

<img width="1015" height="661" alt="DiagramaDeComponentes drawio" src="https://github.com/user-attachments/assets/50dd2776-57d6-4c3d-b0a0-faab02524110" />

**Modelo de dominio orientado a objetos**

<img width="736" height="840" alt="ModeloDeDominio drawio" src="https://github.com/user-attachments/assets/36fdd2d8-ffb4-42df-b3a4-2c877c0693a8" />
