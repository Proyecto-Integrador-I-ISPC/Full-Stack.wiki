Este documento describe la estructura del documento IEE 830, además de la estructura y relación entre las entidades `Usuario` y `Rol` a través de tres enfoques complementarios: **diagrama de clases**, **diagrama entidad-relación (ER)** y **modelo relacional**. Cada uno cumple una función específica en el diseño y documentación del sistema.

## 📑 Índice
1. [Estándar IEEE 830](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Est%C3%A1ndares-de-Documentaci%C3%B3n,-Diagramas-y-Modelos#%EF%B8%8Fest%C3%A1ndar-ieee-830--especificaci%C3%B3n-de-requisitos-de-software)
2. [Diagrama de Clases (UML)](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Est%C3%A1ndares-de-Documentaci%C3%B3n,-Diagramas-y-Modelos#%EF%B8%8Fdiagrama-de-clases-uml)
3. [Diagrama Entidad-Relación (DER)](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Est%C3%A1ndares-de-Documentaci%C3%B3n,-Diagramas-y-Modelos#%EF%B8%8Fdiagrama-entidad-relaci%C3%B3n-er)
4. [Modelo Relacional](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Est%C3%A1ndares-de-Documentaci%C3%B3n,-Diagramas-y-Modelos#%EF%B8%8Fmodelo-relacional)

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

# ● [Ver Documento IEEE 830 - Aquamóvil.pdf](https://github.com/user-attachments/files/22893777/Documento.IEEE.830.-.Aquamovil.pdf)

---

# 🧩 Diagrama de clases (UML)

El **diagrama de clases** representa la estructura lógica del sistema desde una perspectiva **orientada a objetos**.  
Permite visualizar las **clases**, sus **atributos**, **métodos** y las **relaciones** entre ellas.

<img width="732" height="681" alt="Diagrama de Clases  - AquaMóvil" src="https://github.com/user-attachments/assets/bd638ba8-b8c5-4d2d-aa46-98b758026b41" />

## 📚 Clases involucradas

### Clase: `Usuario`
- **Atributos**:
  - `- id: int` → Identificador único del usuario (privado)
  - `- nombre: string` → Nombre del usuario
  - `- correo: string` → Correo electrónico
  - `- contrasenia: string` → Contraseña encriptada
  - `- id_rol: int` → Identificador del rol asignado (clave foránea)
- **Métodos**:
  - `+ registrar()`
  - `+ login()`
  - `+ verDatosPersonales()`
  - `+ editarDatosPersonales()`
  - `+ listarUsuarios()`
  - `+ cambiarRol()`
  - `+ eliminarUsuario()`

### Clase: `Rol`
- **Atributos**:
  - `- id: int` → Identificador único del rol
  - `- nombre: string` → Nombre del rol (por ejemplo: administrador, cliente)

### Clase: `Servicio`
- **Atributos**:
  - `- idservicio: int` → Identificador único del servicio
  - `- nombre: string` → Nombre del servicio
  - `- descripcion: string` → Descripción breve del servicio
  - `- precio: float` → Precio del servicio

### Clase: `UsuarioxServicio`
- **Atributos**:
  - `- idusuarioxservicio: int` → Identificador único del registro
  - `- id_usuario: int` → Clave foránea que referencia a `Usuario`
  - `- id_servicio: int` → Clave foránea que referencia a `Servicio`
  - `- fecha: datetime` → Fecha de contratación o asignación
- **Rol**: esta clase **no representa una entidad del negocio**, sino una **clase asociativa** que implementa la relación **muchos a muchos (N:N)** entre `Usuario` y `Servicio`.

## 🔗 Relaciones entre clases

- Un **Rol** puede estar asignado a **muchos Usuarios** → relación **1:N**
- Un **Usuario** puede tener **muchos Servicios**, y un **Servicio** puede estar asociado a **muchos Usuarios** → relación **N:N**, implementada por `UsuarioxServicio`.


# 🗃️ Diagrama Entidad-Relación (ER)

<img width="1245" height="681" alt="Diagrama Entidad-Relación - AquaMóvil" src="https://github.com/user-attachments/assets/1c461402-2726-40f6-8074-f3a2811f8ac6" />

El **diagrama entidad-relación (ER)** representa las entidades del sistema y las **relaciones** que existen entre ellas desde una perspectiva de **base de datos**.  
Es una herramienta fundamental para el diseño conceptual de la base de datos.

## 🧱 Entidades principales

### Entidad: `Usuario`
- `id` (PK, INT)
- `nombre` (VARCHAR)
- `correo` (VARCHAR)
- `contrasenia` (VARCHAR)
- `id_rol` (FK, INT) → Referencia a `Rol.id`

### Entidad: `Rol`
- `id` (PK, INT)
- `nombre` (VARCHAR)

### Entidad: `Servicio`
- `idservicio` (PK, INT)
- `nombre` (VARCHAR)
- `descripcion` (VARCHAR)
- `precio` (DECIMAL)

### Entidad intermedia: `usuarioxservicio`
- `idusuarioxservicio` (PK, INT)
- `id_usuario` (FK, INT) → Referencia a `Usuario.id`
- `id_servicio` (FK, INT) → Referencia a `Servicio.idservicio`
- `fecha` (DATETIME)

## 🔗 Relaciones

| Relación | Tipo | Descripción |
|-----------|------|--------------|
| **Usuario – Rol** | 1:N | Un rol puede estar asignado a varios usuarios. |
| **Usuario – Servicio** | N:N | Relación muchos a muchos, implementada por `usuarioxservicio`. |

## 🔣 Simbología del ER

- **1:N** → Línea con “pata de gallo” en el extremo N.  
  Ejemplo: `Rol 1 ───────< Usuario`
- **N:N** → Se descompone en dos relaciones **1:N** mediante una entidad intermedia.  
  Ejemplo:  
  `Usuario 1 ───────< usuarioxservicio >────── 1 Servicio`

## 💡 Objetivo

El diagrama ER muestra cómo las entidades están **vinculadas** en la base de datos.  
Permite visualizar claves primarias, claves foráneas y la **cardinalidad** de cada relación, sirviendo como paso previo a la construcción del modelo relacional.

---

# 🧱 Modelo Relacional

El **modelo relacional** describe cómo las entidades y relaciones del sistema se **implementan físicamente** en una base de datos relacional.  
Es la base para generar los scripts SQL y definir las claves primarias, foráneas y tipos de datos.

<img width="911" height="737" alt="Modelo Relacional - AquaMóvil" src="https://github.com/user-attachments/assets/abdefd8e-4328-44bc-ace0-7c429d2b4ee3" />

## 🧩 Tablas del modelo

### Tabla: `Rol`

CREATE TABLE Rol (
  id INT PRIMARY KEY,
  nombre VARCHAR(50)
);

### Tabla: `Usuario`

CREATE TABLE Usuario (
  id INT PRIMARY KEY,
  nombre VARCHAR(100),
  correo VARCHAR(150),
  contrasenia VARCHAR(255),
  id_rol INT,
  FOREIGN KEY (id_rol) REFERENCES Rol(id)
);

### Tabla: `Servicio`

CREATE TABLE Servicio (
  idservicio INT PRIMARY KEY,
  nombre VARCHAR(100),
  descripcion VARCHAR(255),
  precio DECIMAL(10,2)
);

### Tabla: `usuarioxservicio`

CREATE TABLE usuarioxservicio (
  idusuarioxservicio INT NOT NULL AUTO_INCREMENT,
  id_usuario INT DEFAULT NULL,
  id_servicio INT DEFAULT NULL,
  fecha DATETIME DEFAULT NULL,
  PRIMARY KEY (idusuarioxservicio),
  KEY fk_usuario_idx (id_usuario),
  KEY fk_servicio_idx (id_servicio),
  CONSTRAINT fk_servicio FOREIGN KEY (id_servicio) REFERENCES servicio (idservicio),
  CONSTRAINT fk_usuario FOREIGN KEY (id_usuario) REFERENCES usuario (id)
);