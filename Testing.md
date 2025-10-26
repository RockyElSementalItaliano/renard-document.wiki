# 🧪 Seguimiento y Evaluación de Pruebas de Calidad con SonarQube

Este apartado documenta la **implementación técnica de SonarQube** en el proyecto **Renard**, así como el análisis de los resultados obtenidos durante el primer escaneo de calidad del código fuente.

La integración de SonarQube forma parte de la estrategia de **aseguramiento de la calidad del software (SQA)**, permitiendo medir métricas como mantenibilidad, duplicación, vulnerabilidades, cobertura de código y cumplimiento de estándares de desarrollo.

---

## ⚙️ Descripción General del Proceso

El proceso de evaluación de calidad con SonarQube se desarrolló en tres fases principales:

1. **Configuración del entorno:**  
   - Instalación de **Docker**, **Java**, **Node.js** y el contenedor de **SonarQube**.  
   - Creación del proyecto “Renard” dentro del panel de SonarQube y generación del token de acceso.  
   - Configuración del archivo `sonar-project.properties` con los parámetros del análisis.  

2. **Ejecución del análisis:**  
   - Uso del comando `npx sonar-scanner` para iniciar el escaneo desde el entorno local.  
   - Análisis de los módulos desarrollados en **Node.js**, **JavaScript** y **CSS**.  
   - Comunicación directa con el servidor SonarQube en ejecución vía Docker.  

3. **Revisión y seguimiento:**  
   - Verificación de resultados en el panel web de SonarQube.  
   - Identificación de *bugs*, *code smells*, vulnerabilidades y duplicaciones.  
   - Documentación del proceso y registro de resultados para futuras iteraciones de mejora.

---

## 🧾 Documentación y Recursos

📄 **Informe técnico completo:** 
👉 [Acceder al documento Word con la guía de instalación, configuración de SonarQube](https://docs.google.com/document/d/1UqO5QP-C6csbmAUZtKsJeF33OCrE0Prz/edit?usp=drive_link&ouid=110228569048914832767&rtpof=true&sd=true)

📄 **Análisis Resultados del Escaneo de calidad:** 
👉 [Acceder al documento Word con los resultados del escaneo de SonarQube]
(https://docs.google.com/document/d/1xYu7GZ6ECoJo_oxxUbedFSHCYrgicxvX/edit?usp=drive_link&ouid=110228569048914832767&rtpof=true&sd=true)


