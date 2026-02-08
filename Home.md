
---

# 📅 Sistema de Administración de Citas Médicas

## 🧾 Acerca de

Este proyecto consiste en una **aplicación de consola desarrollada en Java** que simula un sistema de administración de citas para un consultorio médico.
El sistema permite **gestionar doctores, pacientes y citas**, asegurando que cada cita esté correctamente relacionada con un doctor y un paciente existentes.

Además, incorpora un **control de acceso mediante usuarios administradores**, de manera que solo los usuarios autorizados pueden realizar operaciones críticas como el alta de doctores, pacientes y la creación de citas.
Toda la información se **almacena en archivos de texto plano en formato CSV**, lo que permite persistencia de datos sin necesidad de una base de datos.

---

## 🏗️ Proyecto

### 📌 Descripción general del sistema

El sistema está diseñado siguiendo una **arquitectura modular**, donde cada clase cumple una responsabilidad específica.
La lógica del programa se divide en cuatro áreas principales:

1. **Modelo de dominio** (Personas, Doctores, Pacientes, Citas).
2. **Control de acceso** (Usuarios y autenticación).
3. **Persistencia de datos** (lectura y escritura de archivos CSV).
4. **Núcleo del sistema** (coordinación de reglas de negocio).

El flujo general del programa se controla desde el método `main`, el cual:

* Carga la información desde archivos CSV.
* Solicita autenticación del administrador.
* Muestra un menú interactivo para operar el sistema.
* Guarda los cambios antes de finalizar.

> 📎 *En la Entrega 1 se incluye el diagrama de flujo que representa este comportamiento general del sistema.*

---

### 🧩 Descripción de clases

#### **Persona**

* **Propósito:** Clase base que representa a una persona genérica.
* **Variables:**

  * `id`: Identificador único.
  * `nombreCompleto`: Nombre completo.
* **Métodos:**

  * `getId()`
  * `getNombreCompleto()`
* **Nota:** Es una abstracción utilizada por Doctor y Paciente para evitar duplicación de código.

---

#### **Doctor (extiende Persona)**

* **Propósito:** Representar a un doctor del consultorio.
* **Variables:**

  * `especialidad`: Especialidad médica.
* **Métodos:**

  * `getEspecialidad()`

---

#### **Paciente (extiende Persona)**

* **Propósito:** Representar a un paciente del consultorio.
* **Variables:**

  * No agrega nuevas variables; reutiliza las de Persona.
* **Métodos:**

  * Hereda los métodos de Persona.

---

#### **Cita**

* **Propósito:** Representar una cita médica.
* **Variables:**

  * `id`: Identificador único de la cita.
  * `fechaHora`: Fecha y hora de la cita (texto, recomendado ISO-8601).
  * `motivo`: Motivo de la cita.
  * `doctorId`: ID del doctor asociado.
  * `pacienteId`: ID del paciente asociado.
* **Métodos:**

  * Getters para cada atributo.

---

#### **Usuario**

* **Propósito:** Manejar la información de acceso al sistema.
* **Variables:**

  * `id`
  * `username`
  * `passwordHash`
  * `rol`
* **Métodos:**

  * `verificarPassword()`
  * `esAdmin()`
  * Getters de atributos.
* **Nota:** Las contraseñas se almacenan usando hash SHA-256.

---

#### **UserManager**

* **Propósito:** Gestionar la autenticación y autorización.
* **Variables:**

  * `usuarios`: Lista de usuarios registrados.
  * `usuarioActual`: Usuario que inició sesión.
* **Métodos principales:**

  * `registrarAdmin()`
  * `login()`
  * `logout()`
  * `esAdmin()`
  * `getUsuarios()`
  * `setUsuarios()`

---

#### **CsvStorage**

* **Propósito:** Manejar la persistencia de datos en archivos CSV.
* **Archivos utilizados:**

  * `doctors.csv`
  * `pacientes.csv`
  * `citas.csv`
  * `usuarios.csv`
* **Funciones principales:**

  * Guardar y cargar listas de doctores, pacientes, citas y usuarios.
  * Escapar caracteres especiales para evitar errores en CSV.

---

#### **Sistema**

* **Propósito:** Núcleo del sistema.
* **Responsabilidades:**

  * Aplicar reglas de negocio.
  * Coordinar doctores, pacientes y citas.
  * Validar permisos de administrador.
  * Delegar persistencia y control de usuarios.
* **Métodos principales:**

  * `altaDoctor()`
  * `altaPaciente()`
  * `crearCita()`
  * `cargarTodo()`
  * `guardarTodo()`

---

## 🧭 Guías

### ⚙️ Requisitos

* Java JDK 11 o superior
* Consola / Terminal
* Git (opcional, para clonar el repositorio)

---

### ▶️ Cómo ejecutar el programa

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/usuario/repositorio.git
   ```

2. Entrar al directorio del proyecto:

   ```bash
   cd repositorio
   ```

3. Compilar el código:

   ```bash
   javac -d . Main.java
   ```

4. Ejecutar el programa:

   ```bash
   java Citas.Main
   ```

5. Usuario por defecto (primer uso):

   * **Usuario:** `admin`
   * **Contraseña:** `admin123`

---

### 📦 Crear un JAR ejecutable

1. Compilar las clases:

   ```bash
   javac -d out Main.java
   ```

2. Crear el archivo JAR:

   ```bash
   jar cfe SistemaCitas.jar Citas.Main -C out .
   ```

3. Ejecutar el JAR:

   ```bash
   java -jar SistemaCitas.jar
   ```

---
