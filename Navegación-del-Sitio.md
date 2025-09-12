## 📑 Índice
1. [Menú Principal (vista cliente)](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Navegaci%C3%B3n-del-Sitio#-men%C3%BA-principal-vista-cliente)
2. [Menú Interno (vista administrador)](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Navegaci%C3%B3n-del-Sitio#men%C3%BA-interno-vista-administrador)
3. [Diagrama de Navegación](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Navegaci%C3%B3n-del-Sitio#-diagrama-de-navegaci%C3%B3n)
4. [Notas](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Navegaci%C3%B3n-del-Sitio#-notas)
---

## 🌐 Menú Principal (vista cliente)
El menú será visible en la parte superior (navbar). Incluirá las siguientes secciones:

### 1. Inicio
Breve presentación del lavadero, promociones destacadas e información general.

### 2. Servicios
Lista de servicios ofrecidos: lavado exterior, completo, aspirado, encerado, detailing.
Incluye tabla de precios actualizados.

### 3. Contacto
Incluye: Formulario de contacto y Botón de WhatsApp.

### 4. Mi cuenta
Incluirá funcionalidades tales como:

* Registro/Login de clientes.
* Historial de reservas.
* Actualización de datos personales.
* Reserva de turnos (calendario con fecha, hora y tipo de servicio).
* Seguimiento de vehículo: estado del auto/moto (ej: en espera → en lavado → en secado → listo).

---

## 🌐Menú Interno (vista administrador)
Los administradores tendrán acceso a un panel interno protegido por login con las siguientes secciones:

### 1. Dashboard
Resumen general del día: autos atendidos, ingresos, próximos turnos.

### 2. Clientes
Listado de clientes registrados, búsqueda y edición de información.

### 3. Reservas
Vista tipo calendario con todos los turnos. Posibilidad de confirmar, cancelar o reagendar.

### 4. Empleados
Gestión de empleados: datos personales, horarios, asignación de turnos.

### 5. Reportes
Ingresos por día/semana/mes, servicios más solicitados, historial de ventas.

### 6. Configuración
Definir precios, establecer horarios de atención, activar/desactivar servicios.

---

## 📊 Diagrama de Navegación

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

---

## 📝 Notas

* El sitio web será público para información general, pero solo clientes registrados podrán reservar turnos.
* Los accesos de Cliente y Administrador estarán protegidos por login con credenciales válidas.
* La navegación puede expandirse en el futuro con nuevas secciones (ej: programas de fidelidad, pagos online).

