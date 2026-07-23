# 📦 Entregable 1 — Instalación y configuración del entorno de desarrollo

!!! example "Peso: 20% de la Unidad 1"
    Este entregable evalúa que tengas un entorno de desarrollo Java/Spring completamente funcional antes de comenzar a programar.

## 🎯 Objetivo

Instalar y configurar todas las herramientas necesarias para desarrollar aplicaciones Spring Boot, y demostrar que el entorno funciona ejecutando un proyecto mínimo.

## 🛠️ Paso a paso

### 1. Instalar el JDK

Instala **JDK 17** (o superior) y verifica la instalación:

```bash
java -version
javac -version
```

Debes ver una salida similar a `openjdk version "17.x.x"`.

### 2. Instalar Maven

```bash
mvn -version
```

Debe reportar la versión de Maven **y** confirmar que apunta al JDK que instalaste en el paso 1.

### 3. Instalar el IDE

=== "IntelliJ IDEA"
    Descarga la edición **Community** (gratuita, suficiente para este curso) desde el sitio oficial de JetBrains. Verifica que el plugin de Spring esté disponible (viene integrado en Ultimate; en Community usarás el soporte Maven estándar).

=== "VS Code"
    Instala el **Extension Pack for Java** y la extensión **Spring Boot Extension Pack** desde el marketplace de VS Code.

### 4. Instalar Postman

Descarga [Postman](https://www.postman.com/downloads/) — lo usarás desde la Unidad 2 para probar tu API REST.

### 5. Instalar el motor de base de datos

Instala **PostgreSQL** (recomendado) o **MySQL**. Confirma que el servicio está corriendo y que puedes conectarte con un cliente (pgAdmin, DBeaver, MySQL Workbench, o línea de comandos).

!!! tip "H2 como respaldo"
    No necesitas PostgreSQL/MySQL funcionando para la Unidad 1 — usaremos **H2 en memoria**. Instálalo desde ya para no bloquearte en la Unidad 2.

### 6. Instalar Git

```bash
git --version
git config --global user.name "Tu Nombre"
git config --global user.email "tu_correo@ejemplo.com"
```

### 7. Prueba de humo: proyecto "Hola Spring"

Genera un proyecto mínimo desde [start.spring.io](https://start.spring.io) con la dependencia `Spring Web`, descomprímelo, y crea un controlador de prueba:

```java title="HolaController.java"
package com.taskflow.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HolaController {

    @GetMapping("/hola")
    public String hola() {
        return "¡Spring Boot está funcionando! 🎉";
    }
}
```

Ejecuta con `mvn spring-boot:run` y visita `http://localhost:8080/hola`.

## 📋 Checklist de entrega

- [ ] Captura de `java -version` mostrando JDK 17+.
- [ ] Captura de `mvn -version`.
- [ ] Captura del IDE abierto con el proyecto de prueba cargado.
- [ ] Captura de Postman abierto (versión y ventana principal).
- [ ] Captura de conexión exitosa a PostgreSQL/MySQL (o consola H2 en `http://localhost:8080/h2-console`).
- [ ] Captura del navegador mostrando la respuesta de `/hola`.
- [ ] Repositorio Git inicializado con un primer commit del proyecto de prueba.

!!! warning "Errores comunes"
    - Instalar un JDK pero que el IDE siga apuntando a una versión distinta (revisa *Project SDK* / *Java: Configure Java Runtime*).
    - Variables de entorno `JAVA_HOME` y `PATH` mal configuradas en Windows — reinicia la terminal tras instalar.
    - Confundir el puerto de PostgreSQL (`5432`) con el de la aplicación (`8080`).

## ✅ Autoevaluación

- [ ] Mi entorno ejecuta un proyecto Spring Boot sin errores.
- [ ] Sé dónde revisar la versión de JDK que usa mi IDE.
- [ ] Tengo Postman, Git y un motor de base de datos listos para la Unidad 2.
