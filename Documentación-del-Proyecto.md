# 📖 Documentación del Proyecto - Aquamóvil
* [Diagrama de Clases](https://drive.google.com/file/d/1TgSbz0cYqks8qZHBE1n1HsjhbNbYfCae/view?usp=sharing)
* Diagrama Entidad-Relación (a agregar)
* Modelo Relacional (a agregar)

## 📂 Estructura de Carpetas
### Frontend

Dentro de esta carpeta estará toda la parte visual y lógica de la aplicación que interactúa directamente con el usuario.

1. General/

* index.html → Página principal del sitio.
* services.html → Página de servicios (lavados, detailing, etc.).
* about.html → Página "Acerca de nosotros".
* register.html → Página de registro de clientes para crear cuenta.

2. Customer/

* customer.html → Página principal del cliente con su información personal.
* customerShifts.html → Gestión de turnos del cliente.
* customerCar.html → Seguimiento de vehículo y trazabilidad de lavados realizados.
* customerLogin.html → Página de inicio de sesión para clientes.

3. Admin/

* admin.html → Dashboard principal del administrador con resumen general.
* adminClientes.html → Gestión de clientes.
* adminEmpleados.html → Gestión de empleados y horarios.
* adminReservas.html → Gestión de reservas/turnos.
* adminReportes.html → Reportes de ingresos, servicios más solicitados, historial de ventas.
* adminConfig.html → Configuración de servicios, precios, horarios.
* adminLogin.html → Página de inicio de sesión para administradores.

4. Styles/

* style.css → Estilos generales.
* customerStyle.css → Estilos específicos para vistas del cliente.
* adminStyle.css → Estilos específicos para vistas del administrador.

5. Public/

Contendrá imágenes y recursos estáticos usados en las vistas generales.

6. JS/

Toda la lógica de negocio en JavaScript (frontend).

### Backend

Dentro de esta carpeta se desarrollará el Backend en Python que dará soporte a la aplicación, incluyendo rutas, controladores, base de datos, seguridad, etc.

## 🌐 Navegación del Sitio - Aquamóvil

### Menú principal (vista cliente)
El menú será visible en la parte superior (navbar). Incluirá las siguientes secciones:

1. Inicio
Breve presentación del lavadero, promociones destacadas e información general.

2. Servicios
Lista de servicios ofrecidos: lavado exterior, completo, aspirado, encerado, detailing.
Incluye tabla de precios actualizados.

3. Acerca de
Información específica del lavadero: historia, misión, visión, contacto.
Incluye: Ubicación en Google Maps, Botón de WhatsApp y Formulario de contacto.

4. Mi cuenta
Incluirá funcionalidades tales como:

* Registro/Login de clientes.
* Historial de reservas.
* Actualización de datos personales.
* Reserva de turnos (calendario con fecha, hora y tipo de servicio).
* Seguimiento de vehículo: estado del auto/moto (ej: en espera → en lavado → en secado → listo).

### Menú interno (vista administrador)
Los administradores tendrán acceso a un panel interno protegido por login con las siguientes secciones:

1. Dashboard
Resumen general del día: autos atendidos, ingresos, próximos turnos.

2. Clientes
Listado de clientes registrados, búsqueda y edición de información.

3. Reservas
Vista tipo calendario con todos los turnos. Posibilidad de confirmar, cancelar o reagendar.

4. Empleados
Gestión de empleados: datos personales, horarios, asignación de turnos.

5. Reportes
Ingresos por día/semana/mes, servicios más solicitados, historial de ventas.

6. Configuración
Definir precios, establecer horarios de atención, activar/desactivar servicios.

## 📊 Diagrama de navegación:

  C [Cliente - Inicio] --> B [Servicios]
  C --> C [Precios]
  C --> D [Reservar turno]
  C --> E [Seguimiento de vehículo]
  C --> F [Contacto]
  C --> G [Mi cuenta]

  A [Admin - Panel] --> I [Dashboard]
  A --> J [Clientes]
  A --> K [Reservas]
  A --> L [Empleados]
  A --> M [Reportes]
  A --> N [Configuración]

## 📝 Notas

* El sitio web será público para información general, pero solo clientes registrados podrán reservar turnos.
* Los accesos de Cliente y Administrador estarán protegidos por login con credenciales válidas.
* La navegación puede expandirse en el futuro con nuevas secciones (ej: programas de fidelidad, pagos online).
---
# 👥Roles asignados.

Esta sección establece los roles de trabajo para el proyecto.

* Astrid Luppi: desarrolladora frontend 

* Abigail Picone: scrum master (documentación) 

* Irina Pirles: desarrolladora backend

* Ariel Fernández: desarrollador frontend 

* Marcela Villanueva: desarrolladora backend

* Mauricio Pucheta: desarrollador backend

---

# 🗂️**Estándares de Documentación y Modelos** 

## **1\. Estándar IEEE 830 – Especificación de Requisitos de Software**

En el proyecto **AquaMóvil** aplicaremos el estándar **IEEE 830** para estructurar los documentos de requisitos.  
 Esto nos permitirá tener una guía clara y uniforme de lo que el sistema debe hacer.

Se incluirán:

* **Introducción**: descripción general del sistema AquaMóvil (gestión de pedidos de servicio de lavado de autos a domicilio).

* **Requisitos funcionales**: por ejemplo, registro de usuarios, solicitud de servicio, confirmación de turnos.

* **Requisitos no funcionales**: disponibilidad del sistema, usabilidad en móviles, seguridad de datos personales.

* **Interfaces del usuario**: páginas principales (por el momento implementaremos: Inicio, Servicios, Contacto. Con expectativas de expandir).

* **Restricciones**: limitaciones técnicas y alcance del proyecto.

**Aplicación al proyecto**: Cada vez que se definan nuevas funcionalidades o se actualicen requerimientos, se documentará siguiendo esta estructura, garantizando que todo el equipo use el mismo formato.

---

## **2\. Modelo Entidad–Relación (DER)**

Para representar la **base de datos** de AquaMóvil, se utilizará un **DER** que muestre las entidades, atributos y relaciones.

Ejemplo de entidades y relaciones en el proyecto:

* **Usuario** (id\_usuario, nombre, email, teléfono)

* **Vehículo** (id\_vehículo, marca, modelo, patente)

* **Servicio** (id\_servicio, tipo, precio, duración)

* **Pedido** (id\_pedido, fecha, estado)

 **Relaciones**:

* Un **Usuario** puede registrar varios **Vehículos**.

* Un **Usuario** puede realizar muchos **Pedidos**.

* Cada **Pedido** se asocia a un **Servicio** y a un **Vehículo**.

Esto se representará en diagrams.net para que quede visual en la carpeta `diagramas/`.

---

## **3\. Modelo Relacional**

A partir del DER, se pasará al **modelo relacional**, definiendo tablas con sus claves primarias y foráneas.

Ejemplo aplicado a AquaMóvil:

**Tabla Usuario**

* id\_usuario (PK)

* nombre

* email

* teléfono

**Tabla Vehículo**

* id\_vehículo (PK)

* marca

* modelo

* patente

* id\_usuario (FK)

**Tabla Servicio**

* id\_servicio (PK)

* tipo

* precio

* duración

**Tabla Pedido**

* id\_pedido (PK)

* fecha

* estado

* id\_usuario (FK)

* id\_servicio (FK)

* id\_vehículo (FK)

**Aplicación al proyecto**: Esto permitirá estructurar los datos de forma lógica y consistente para futuras implementaciones en bases de datos.

---

