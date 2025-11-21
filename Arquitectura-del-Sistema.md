## Titulo del Proyecto:
#### `Renard`

## Fecha:
#### `1 de Noviembre de 2025`

## Elaborado por:
#### `TEAM RENARD`

### 0. Historial de Versiones

Versión | Fecha | Autor | Descripción   del Cambio
-- | -- | -- | --
1.0 | 1/11/2025 | Alejandro Rudas | Creación del   documento

## Tabla de Contenido

- **1. Introducción**
- **2. Descripción del Problema**
- **3. Objetivos**
  - 3.1. Objetivo General
  - 3.2. Objetivos Específicos
- **4. Solución Propuesta**
- **5. Propuesta Arquitectónica**
  - 5.1. Estilo y Patrones Arquitectónicos
  - 5.2. Vista Lógica (Diagrama de Componentes o de Clases)
  - 5.3. Vista de Implementación (Despliegue)
  - 5.4. Requisitos y Atributos de Calidad
- **6. Stack Tecnológico**
  - 6.1. Backend (Lenguajes y Frameworks)
  - 6.2. Frontend (Lenguajes y Frameworks)
  - 6.3. Base de Datos
  - 6.4. Librerías y Dependencias Principales
- **7. Requisitos de Hardware y Despliegue**
- **8. Consideraciones y Supuestos**


***

## 1. Introducción

El proyecto busca revolucionar la gestión de reservas en restaurantes mediante un modelo de agendamiento anticipado.

En respuesta a la demanda de conveniencia y personalización del comensal moderno, la plataforma eleva la experiencia del cliente al asegurar que la mesa, el ambiente y las preferencias específicas estén listas antes de su llegada.

Este servicio garantiza la disponibilidad y la atención adecuada para cualquier evento (cena íntima, reunión de negocios, etc.). Al fomentar la planificación y anticipación, la plataforma crea una relación más estrecha y beneficiosa entre clientes y restaurantes, transformando la manera de disfrutar la comida fuera de casa.

## 2. Problema

Los restaurantes enfrentan dificultades operativas y de planificación debido a la gestión manual de reservas y la presentación obsoleta de menús. Esta dependencia en procesos manuales resulta en:

1. Errores frecuentes en la asignación de mesas.

2. Tiempos de espera inesperados para los clientes.

3. Ineficiencia en la gestión de la ocupación.

4. Una experiencia inicial deficiente al ordenar y una baja satisfacción general del cliente.

## 3. Solución Propuesta

El proyecto busca optimizar la planificación, la experiencia del cliente y la operatividad inicial de los restaurantes mediante el desarrollo de un sistema digital enfocado en reservas y digitalización de menús, compuesto por:

* Aplicación web: Para administradores generales y restaurantes (gestión de la parrilla de reservas y actualización del menú digital).

* Aplicativo móvil: Para clientes (agendamiento anticipado y visualización del menú digital).

### Justificación

Actualmente, los restaurantes enfrentan la ineficiencia y los errores derivados de la gestión manual de reservas y la presentación estática/obsoleta de sus menús. Nuestro sistema aborda estos problemas de planificación y experiencia, esperando lograr los siguientes beneficios clave:

* Reducir los errores en la asignación de reservas y mejorar la planificación de la cocina.

* Incrementar la tasa de ocupación de mesas en un 20%.

* Reducir los tiempos de espera iniciales para los clientes en un 30% (gracias a la reserva anticipada y el menú digital).

* Mejorar la satisfacción del cliente con la experiencia de reserva y bienvenida en un 15% en el primer año.

## 4. Objetivos

### 4.1 Objetivo General

Optimizar la planificación operativa y elevar la experiencia inicial del comensal en restaurantes, mediante el desarrollo de un sistema digital integral de agendamiento anticipado y gestión de menús, eliminando la ineficiencia de los procesos manuales.

### 4.2 Objetivos Específicos

Los objetivos específicos del proyecto, orientados a la implementación y métricas de negocio, son:

1. Implementar la aplicación móvil para clientes antes de la semana 12. 
2. Lograr que al menos el 30% de los restaurantes aliados usen activamente el sistema en el primer semestre. 
3. Incrementar la tasa de ocupación de mesas de los restaurantes aliados en un 20%. 
4. Reducir los tiempos de espera y atención inicial en el restaurante en un 30%. 
5. Mejorar la satisfacción del cliente con el proceso de reserva y bienvenida en un 15% en el primer año.

## 5. Propuesta Arquitectónica

### 5.1. Estilo y Patrones Arquitectónicos

1. Se propone una Arquitectura de Tres Capas (Three-Tier Architecture), que es escalable, mantenible y adecuada para separar las responsabilidades del sistema web y móvil.

2. Patrón Dominante: Modelo-Vista-Controlador (MVC), aplicado en las interfaces Web y API para estructurar la lógica de la aplicación.


Estilo: API RESTful para la comunicación entre el Frontend (Web/Móvil) y el Backend

### 5.2. Vista Lógica (Diagrama de Componentes o de Clases)

### **Arquitectura de Componentes**

La solución se estructura en capas lógicas que interactúan mediante API RESTful:

| Capa | Descripción | Responsabilidades Clave |
| :--- | :--- | :--- |
| **🎨 Interfaz de Usuario** | Frontend web y móvil para clientes y administradores | Formularios de reservas, dashboard de gestión, visualización de disponibilidad |
| **⚙️ Lógica de Negocio** | Backend con reglas de negocio y validaciones | Gestión completa de reservas, asignación de mesas, administración de menús |
| **💾 Acceso a Datos** | Capa de abstracción para persistencia | Operaciones CRUD sobre usuarios, reservas, mesas y elementos del menú |
| **🗄️ Base de Datos** | Almacenamiento persistente de información | Conservación de todos los datos del sistema de manera estructurada |

### 5.3. Vista de Implementación (Despliegue)

**Entorno de Producción:**

* **OS:** `Debian 13.1.0 Trixie`

* **Virtualización:** `VirtualBox 6.1+`

* **Servicios:** `MariaDB + Node.js + Express`

**Flujo de despliegue:**

#### Secuencia exacta del plan de implantación
`1. su -  # Contraseña: adminroot`

`2. sudo apt update && sudo apt upgrade -y`

`3. curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -`

`4. sudo apt install -y nodejs mariadb-server git vim`

`5. sudo systemctl enable mariadb && sudo systemctl restart mariadb`

`6. mysql -u root -p -e "CREATE DATABASE renard_db;"`

`7. mysql -u root -p -e "CREATE USER 'renard_user'@'localhost' IDENTIFIED BY 'adminroot';"`

`8. mysql -u root -p -e "GRANT ALL PRIVILEGES ON renard_db.* TO 'renard_user'@'localhost';"`

`9. mysql -u root -p -e "FLUSH PRIVILEGES;"`

`10. mysql -u renard_user -p renard_db < renard_db.sql`

`11. cd renard_oficial/backend && node src/config/db/connect.js`

### 5.4. Requisitos y Atributos de Calidad

**Disponibilidad:** 98.5% (mantenimientos fuera de horario pico)

**Rendimiento:**

* Respuesta API < 800ms

* Carga interfaz < 4 segundos

* Soporte para 50 usuarios concurrentes (escala VirtualBox)

**Seguridad:**

* Autenticación JWT + bcrypt

* CORS configurado para dominios específicos

* Variables de entorno con dotenv

* Sanitización de inputs SQL injection

**Escalabilidad:**

* Arquitectura modular para futuros microservicios

* MariaDB con índices optimizados para consultas de reservas

* Configuración VirtualBox escalable (4GB RAM → 8GB)

## 6. Definiciones Técnicas

### 6.1. Lenguajes de Programación y Frameworks

**Backend:**

* **Lenguaje:** JavaScript (Node.js v18+ LTS)

* **Framework:** Express.js 4.18+

* **Base de Datos:** mysql2 para MariaDB

* **Autenticación:** JWT + bcryptjs

* **Variables:** dotenv para configuración

**Frontend Web:**

* **Estructura:** HTML5 semántico

* **Estilos:** CSS3 responsive

* **Interactividad:** JavaScript ES6+

* **HTTP Client:** Fetch API nativa

**Infraestructura:**

**Virtualización:** VirtualBox 6.1+

**Sistema Operativo:** Debian 13.1.0

**Gestor Servicios:** systemd

### 6.2. Lenguaje de Programación de Base de Datos

**SGBD:** MariaDB 11.8.3
**Lenguaje:** SQL estándar ANSI

**Características:**

* Transacciones ACID completas

* Motores de almacenamiento InnoDB

* Índices B-tree para búsquedas rápidas

* Foreign keys con integridad referencial

### 6.3 Extensiones y Librerias Requeridas

**Backend (package.json)**

Librería | Versión | Función en el Proyecto | Categoría
-- | -- | -- | --
express | 4.18.2 | Framework principal para construir la API RESTful. Es el núcleo del servidor. | Núcleo
mysql2 | 3.6.0 | Cliente de MySQL para conectar la aplicación Node.js a la base de datos relacional. | Base de Datos
cors | 2.8.5 | Permite o restringe las peticiones de recursos desde un dominio diferente (crucial para conectar el frontend/móvil con el backend). | Comunicaciones
dotenv | 16.3.1 | Carga variables de entorno (claves secretas, puertos, credenciales de BD) desde un archivo .env para mayor seguridad. | Seguridad/Configuración
jsonwebtoken | 9.0.2 | Crea y verifica tokens JWT para la autenticación de usuarios (Administradores y Clientes). | Seguridad/Auth
bcryptjs | 2.4.3 | Algoritmo de hashing para cifrar y proteger las contraseñas de los usuarios antes de guardarlas en la base de datos. | Seguridad/Cifrado

**Frontend:**

* APIs nativas del navegador (Fetch, LocalStorage)

* CSS Grid/Flexbox para layouts responsive

* Date API para manejo de fechas

## 7. Requisitos de Hardware y Despliegue

**VirtualBox - Especificaciones Tecnicas**

Componente | Especificación
-- | --
Sistema Operativo | Debian 13.1.0 amd64
Memoria RAM | 4GB base (escalable a 8GB)
Procesador | 4 cores virtuales
Almacenamiento | 20GB disco dinámico VDI
Configuración de Red | Adaptador Puente + Red Interna
Memoria de Video | 16MB VMSVGA

**Configuración de Servicios:**

Servicio | Tecnología
-- | --
Servidor Web | Node.js + Express.js
Base de Datos | MariaDB 11.8.3
Acceso Remoto | SSH server
Gestión de Servicios | systemd

**Monitoreo:**

Componente | Comando/Ubicación
-- | --
Logs de Base de Datos | /var/log/mysql/error.log
Estado de Servicios | systemctl status mariadb
Verificación de BD | mysql -u renard_user -p -e "SHOW DATABASES;"

## 8. Consideraciones

**Técnicas:**

* CORS configurado para frontend-backend communication

* Pool de conexiones mysql2 para performance

* Variables de entorno para credenciales BD (.env)

* Validación de datos en ambos lados (frontend/backend)

**Operacionales:**

* Backup manual de base de datos mediante mysqldump

*Verificación estado servicios con systemctl

* Testing conexión BD con node src/config/db/connect.js

* Documentación de configuración en wiki GitHub

**Seguridad:**

* **Contraseñas segregadas:** adminroot (root) ≠ developer (usuario)

* **Usuario BD dedicado:** renard_user con permisos específicos

* **Acceso localhost:** MariaDB configurado solo para conexiones locales

* **Actualizaciones:** sudo apt update regular

**Limitaciones Conocidas:**

* **Monolítico:** Arquitectura actual no permite escalado independiente

* **Virtualizado:** Dependencia de recursos VirtualBox

* **Manual:** Proceso de despliegue requiere intervención manual

* **Backups:** No automatizados en versión actual