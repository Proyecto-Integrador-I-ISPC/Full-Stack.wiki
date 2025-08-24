# 📖 Documentación del Proyecto - Aquamóvil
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
# Roles asignados.

Esta sección establece los roles de trabajo para el Proyecto Aquamovil.

* -Astrid Luppi: desarrolladora frontend. 

* -Abigail Picone: scrum master (documentación). 

* -Irina Pirles: desarrolladora backend.

* -Ariel Fernandez:desarrollador frontend. 

* -Marcela Villanueva: desarrolladora backend.

* -Mauricio Pucheta: desarrollador backend.



