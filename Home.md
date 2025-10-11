# Wiki - Proyecto AquaMóvil

Bienvenido a la documentación de **AquaMóvil**. Aquí encontrarás un índice con todas las secciones del proyecto.

## 📖 Documentación (en constante actualización)

* **[Diagrama de Clases](https://drive.google.com/file/d/1ddYKtSA_nJyO5zlAkif1asCUtk_yKo1T/view?usp=sharing)**
* **[Diagrama Entidad-Relación](https://drive.google.com/file/d/1uhTKJdX6foJsVKEr3Fgz8oz3SKEPF667/view?usp=sharing)**
* **[Modelo Relacional](https://drive.google.com/file/d/1lKTYh5jzpYN2EZ1oQhkyanNTenwY96nE/view?usp=sharing)**
* **[Documento IEEE 830](https://docs.google.com/document/d/1J-nDYUNxK3hYRWdTx5y5gou-lHWX1Zhyhs79AY83jnw/edit?usp=sharing)**

# 📘 Documentación técnica: Diagramas y modelo de datos

Este documento describe la estructura y relación entre las entidades `Usuario` y `Rol` a través de tres enfoques complementarios: **diagrama de clases**, **diagrama entidad-relación (ER)** y **modelo relacional**. Cada uno cumple una función específica en el diseño y documentación del sistema.

---

## 🧩 Diagrama de clases (UML)

El diagrama de clases representa la estructura lógica del sistema desde una perspectiva orientada a objetos. Define las clases, sus atributos, métodos y relaciones.

### Clases involucradas

#### Clase: `Usuario`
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

#### Clase: `Rol`
- **Atributos**:
  - `- id: int` → Identificador único del rol
  - `- nombre: string` → Nombre del rol (ej. administrador, cliente)

### Relación entre clases

- Un **rol** puede estar asignado a **muchos usuarios** → relación **1:N**
- Se representa con una **línea recta** entre las clases, con multiplicidades: Usuario * ──────────────── 1 Rol

---

## 🗃️ Diagrama entidad-relación (ER)

El diagrama ER representa las entidades del sistema y sus relaciones desde una perspectiva de base de datos. Es útil para visualizar cómo se estructuran los datos y cómo se vinculan.

### Entidades

#### Entidad: `Usuario`
- `id` (PK, INT)
- `nombre` (VARCHAR)
- `correo` (VARCHAR)
- `contrasenia` (VARCHAR)
- `id_rol` (FK, INT) → Referencia a `Rol.id`

#### Entidad: `Rol`
- `id` (PK, INT)
- `nombre` (VARCHAR)

### Relación

- **Nombre**: "tiene"
- **Tipo**: 1:N (uno a muchos)
- **Dirección**: Un rol puede estar asignado a varios usuarios

### Simbología

- Se utiliza una **línea recta** entre las entidades
- En el extremo de `Rol`: `1`
- En el extremo de `Usuario`: `N` o `∞`

Ejemplo visual: Usuario ∞ ──────────────── 1 Rol

---

## 🧱 Modelo relacional

El modelo relacional define cómo se implementan las entidades y relaciones en una base de datos relacional. Es la base para generar scripts SQL y estructurar tablas.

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

Relación
- id_rol en la tabla Usuario actúa como clave foránea que referencia a Rol.id
- Esto establece una relación uno a muchos: varios usuarios pueden compartir el mismo rol

## 📑 Índice
1. **[Estructura del Proyecto](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Estructura-del-Proyecto)**
2. **[Estándares de Documentación, Diagramas y Modelos - IEEE 830, DDC, DER y Modelo Relacional](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Est%C3%A1ndares-de-Documentaci%C3%B3n,-Diagramas-y-Modelos)**
3. **[Historias de Usuarios y Criterios de Aceptación](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Historias-de-Usuario-y-Criterios-de-Aceptaci%C3%B3n-%E2%80%93-AquaMovil)**
4. **[Navegación del Sitio - Menú Cliente, Menú Administrador y Diagrama de Navegación](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Navegaci%C3%B3n-del-Sitio)**
5. **[Roles del Equipo](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Roles-del-Equipo)**
6. **[Sprint 0 - Registro de Ceremonias Scrum](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Sprint-0-%E2%80%90-Registro-de-Ceremonias-Scrum)**
7. **[Sprint 1 - Registro de Ceremonias Scrum](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Sprint-1-%E2%80%90-Registro-de-Ceremonias-Scrum)**
8. **[Sprint 2 - Registro de Ceremonias Scrum](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Sprint-2-%E2%80%90-Registro-de-Ceremonias-Scrum)**
9. **[Sprint Planning](https://github.com/Proyecto-Integrador-I-ISPC/Full-Stack/wiki/Sprint-Planning)**
