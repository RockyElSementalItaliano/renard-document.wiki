## **Proceso y Diagrama de Despliegue**

### **1. Introducción**

Este documento detalla el proceso paso a paso de la instalación y configuración de herramientas en Debian (versión 13 en desarrollo). Incluye cada error encontrado, su causa probable y los comandos ejecutados para resolverlo. El enfoque principal fue descargar el proyecto desde GitHub, MariaDB para bases de datos, y una aplicación Node.js  “Renard” 


### **Objetivos**

* Instalar y configurar el entorno
* Instalar Node js
* Configurar MariaDB e importar una base de datos (renard.db.sql).
* Desplegar el proyecto Renard_oficial.

### **Entorno Inicial**

* Sistema: Debian Trixie (testing).
* Usuario: root y developer.
* Dependencias base: apt update ejecutado al inicio.

### **Herramientas Utilizadas**

1. Configuración de Despliegue
2. Instalación de Debian Linux
3. Configuración del Sistema
4. Instalación de Node.js y npm
5. Instalación y Configuración de MariaDB
6. Desarrollo del Backend (Express.js)
7. Desarrollo del Frontend (HTML/CSS/JS)
8. Integración Full-Stack
9. Configuración de Red y Acceso
10. Pruebas y Verificación

## **BASE DE DATOS:**
MariaDB - Sistema de gestión de bases de datos Versión: 11.8.3

## **INFRAESTRUCTURA:**

* VirtualBox - Virtualización
* Debian 13 - Sistema operativo
* Systemd - Gestión de servicios

## **BACKEND**

* Node.js - Entorno de ejecución JavaScript   Versión: 24.11.1
* Express.js - Framework web minimalista
* MySQL2 - Cliente MySQL para Node.js
* CORS - Middleware para cross-origin
* dotenv - Variables de entorno

## **FRONTEND**

* HTML5 - Estructura semántica
* CSS3 - Estilos y diseño responsive
* JavaScript ES6 - Interactividad

## **CONFIGURACIÓN**

* Nombre VM: Renard
* Tipo: Linux 64-bit
* Memoria: 4GB RAM
* Almacenamiento: 20GB disco dinámico
* Red: NAT + Red Interna
* ISO: debian-13.1.0-amd64-netinst

## **PAQUETES A INSTALAR:**

* SSH server
* Standard system utilities


Categoría | Parámetro | Valor
-- | -- | --
General | Nombre | Renard
  | Sistema Operativo | Debian (64-bit)
Sistema | Memoria Base (RAM) | 4096 MB
  | Procesadores | 4
  | Orden de Arranque (Boot Order) | Floppy, Optical, Hard Disk
  | Aceleración | Nested Paging, KVM Paravirtualization
Display (Video) | Memoria de Video | 16 MB
  | Factor de Escala (Scale Factor) | 1.2
  | Controlador Gráfico (Graphics Controller) | VMSVGA
Almacenamiento (Storage) | Controlador IDE | Enabled
  | Dispositivo Primario IDE | Optical Drive (Empty)
  | Controlador SATA | Enabled
  | Disco Virtual (SATA Port 0) | debian-web-server.vdi (20 GB, Normal)
Audio | Host Driver | Default
  | Controlador | ICH AC97
Red (Network) | Adaptador 1 | Intel PRO/1000 MT Desktop
  | Modo | Bridged Adapter
  | Adaptador Host | Realtek PCIe GbE Family Controller
USB | Controlador USB | OHCI, EHCI
Carpetas Compartidas (Shared Folders) | Carpetas Compartidas | None

## **INSTALACIÓN DE DEBIAN 13**

* Iniciar desde ISO
* Configurar red (DHCP)
* Establecer contraseñas:
   * **Root:** `password`
   * **Usuario:** `admin`
* Particionado automático
* Seleccionar paquetes:
   * `SSH server`
   * `System utilities`
* Reiniciar sistema

## **COMANDOS EJECUTADOS:**

Categoría | Descripción | Comando(s)
-- | -- | --
Acceso Root | Acceder como usuario root (si es necesario) | su -Contraseña: adminroot
Configuración de Usuario | Crear un nuevo usuario no-root | sudo adduser developer Contraseña: ""
Añadir usuario al grupo sudo para permisos de administrador | usermod -aG sudo developer |  
Actualización del Sistema | Actualizar lista de paquetes y actualizar el sistema | sudo apt update && sudo apt upgrade -y
Instalación de Herramientas | Instalar herramientas básicas de red y desarrollo | sudo apt install -y curl wget git vim
Instalación de Node.js | Añadir repositorio de NodeSource (LTS) | `curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -`
Instalar Node.js | sudo apt install -y nodejs |  
Verificar instalación | node --versionnpm --version |  
Editor de Código | Descargar Visual Studio Code (.deb 64-bit) | Descargar VS Code

## **CONFIGURACION BASE DE DATOS**

Categoría | Descripción | Comando
-- | -- | --
Crear Base de Datos | Crear la base de datos principal | CREATE DATABASE renard_db;
Crear Usuario | Crear usuario con contraseña segura | CREATE USER 'renard_user'@'localhost' IDENTIFIED BY 'adminroot';
Otorgar Privilegios | Conceder todos los permisos sobre la base de datos | GRANT ALL PRIVILEGES ON renard_db.* TO 'renard_user'@'localhost';
Aplicar Cambios | Recargar los privilegios en MySQL | FLUSH PRIVILEGES;
Verificación | Confirmar que el usuario fue creado correctamente | SELECT user, host FROM mysql.user;
Salir | Finalizar sesión en MySQL | EXIT;

## **VERIFICACIÓN INSTALACIÓN MARIADB Y USUARIO CREADO**

## **Verificación MariDB running**
sud systemctl status mariadb

<img width="1055" height="496" alt="image" src="https://github.com/user-attachments/assets/ef639b7d-d3aa-473f-ad7c-55c8fadc7b62" />

## **Probar la conexión con el nuevo usuario**
mysql -u renard_user -p -e “SHOW DATABASES;”

<img width="831" height="546" alt="image" src="https://github.com/user-attachments/assets/5d8e1176-72ce-4e20-873b-e2921abdd58e" />

## **ver privilegios del usuario**
mysql -u root -p -e “show grants for ‘renard_user’@’localhost’;”

<img width="1055" height="240" alt="image" src="https://github.com/user-attachments/assets/77d7dc01-f220-48b6-86e9-214aef54034d" />

## **GESTIÓN DE MariaDB E IMPORTACION DE DATOS**

Categoría | Descripción | Comando
-- | -- | --
Habilitar Servicio | Habilitar MariaDB para que inicie automáticamente | sudo systemctl enable mariadb
Reiniciar Servicio | Reiniciar el servicio de MariaDB | sudo systemctl restart mariadb
Monitorear Logs | Ver logs en tiempo real del servicio | sudo tail -f /var/log/mysql/error.log
Importación de Datos | Seleccionar la base de datos destino | USE renard_db;
Importación de Datos | Importar datos desde archivo SQL (desde terminal) | mysql -u renard_user -p renard_db < renard_db.sql

## **PROYECTO Node.js**

#### 1. Importar el proyecto en la máquina virtual del proyecto en el Navegador 

<img width="901" height="479" alt="image" src="https://github.com/user-attachments/assets/7518617b-06e7-4474-a5e6-08f679517cb1" />


## 2. **Ingresar a Github y descargar el zip del proyecto**

<img width="901" height="448" alt="image" src="https://github.com/user-attachments/assets/2cf5292e-b47b-4a7f-bc57-2a91c4fbf159" />

## 3. **ingresar a la terminal**

<img width="900" height="526" alt="image" src="https://github.com/user-attachments/assets/4a717ad9-c62e-4cc7-b4bd-a993da221399" />

## 4. **Ingresar a la carpeta de descargas con los siguientes comandos**

* **Para mirar los directorios:**
`la -ls`

* **Buscamos el nombre de la carpeta de descargas:**
`cd Descargas`

<img width="801" height="464" alt="image" src="https://github.com/user-attachments/assets/eb296b23-3854-4fa1-8fa0-bd9c8d6fbcce" />

* **Descomprimir:**
`unzip renard_oficial-main.zip`

* **Abrir en Vs Code el proyecto**

<img width="901" height="522" alt="image" src="https://github.com/user-attachments/assets/beb45deb-b86a-4dab-9e3f-7e06973035a6" />

* **Ingresamos a el archivo `connect.js` en la terminal de Vs Code:**
* `cd renard_oficial/backend`

Esto con la intención de configurar la conexión base hacia la base de datos y realizar un Test.

* **Ejecutamos el siguiente comando para verificar nuestro proyecto con la conexion a la base de datos:**
`node src/config/db/connect.js`

<img width="773" height="449" alt="image" src="https://github.com/user-attachments/assets/ee2618ec-a9d8-478d-a542-645724daefe1" />

## **Demas configuraciones**

* `app.js`

<img width="568" height="595" alt="image" src="https://github.com/user-attachments/assets/840aa553-05db-41c9-8c9c-26bceb88f032" />

<img width="731" height="606" alt="image" src="https://github.com/user-attachments/assets/79fd50b9-f004-42fb-867b-313da6422ea1" />

<img width="590" height="605" alt="image" src="https://github.com/user-attachments/assets/b22ed499-3ff9-4181-bd4c-b2829454c3bd" />

<img width="848" height="248" alt="image" src="https://github.com/user-attachments/assets/e8c5e6fa-6392-44c6-9fcb-812e8b3a53b4" />


* `.env`

<img width="901" height="442" alt="image" src="https://github.com/user-attachments/assets/2ad0112b-d36f-4210-bfe9-d254a165bcc7" />


