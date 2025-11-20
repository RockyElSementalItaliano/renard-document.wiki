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

La solución se desplegará utilizando un enfoque de Nube (Cloud) para garantizar la estabilidad y la escalabilidad.

* **Servidor de Aplicaciones (Backend):** Servidores en la nube (ej. AWS EC2, Google Cloud) que ejecutan la lógica de negocio (Node.js/Express) y exponen la API REST.

* **Base de Datos (BD):** Se recomienda usar un servicio de BD gestionado (ej. Amazon RDS o Google Cloud SQL) con MySQL para garantizar la estabilidad y confiabilidad.

* **Frontend (Web):** Alojado en servicios de almacenamiento estático (ej. AWS S3 o Firebase Hosting).

* **Aplicación Móvil:* Distribuida a través de tiendas oficiales (Google Play y posiblemente App Store).

### 5.4. Requisitos y Atributos de Calidad