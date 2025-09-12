## 📑 Índice
1. [Estándar IEEE 830](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Est%C3%A1ndares-de-Documentaci%C3%B3n-y-Modelos#%EF%B8%8Fest%C3%A1ndar-ieee-830--especificaci%C3%B3n-de-requisitos-de-software)
2. [Modelo Entidad-Relación (DER)](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Est%C3%A1ndares-de-Documentaci%C3%B3n-y-Modelos#%EF%B8%8Fmodelo-entidadrelaci%C3%B3n-der)
3. [Modelo Relacional](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Est%C3%A1ndares-de-Documentaci%C3%B3n-y-Modelos#%EF%B8%8Fmodelo-relacional)

---

## 🗂️Estándar IEEE 830 – Especificación de Requisitos de Software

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

##  🗂️Modelo Entidad–Relación (DER)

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

## 🗂️Modelo Relacional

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
