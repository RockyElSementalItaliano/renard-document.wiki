
## PLANTILLA 6: PLAN DE PRUEBAS (ENFOQUE JMETER)

*Propósito:* Definir el alcance, los objetivos, los recursos y los casos de prueba para asegurar que el sistema cumple con los requisitos funcionales y, crucialmente, con los requisitos no funcionales de rendimiento y carga utilizando Apache JMeter, antes del Go-Live.


### Información General del Proyecto

<!--StartFragment--><h2 data-pm-slice="1 4 []">Información General del Proyecto</h2>
Campo | Detalle
-- | --
Proyecto | [Nombre del Sistema a Implantar]
Versión del Software a Probar | [Número de Versión]
Entorno de Prueba | Pre-Producción (similar a Producción en hardware y volumen de datos)
Fecha de Inicio de Pruebas | [Día/Mes/Año]
Fecha de Fin de Pruebas (Aprobación UAT) | [Día/Mes/Año]

### Integrantes del Equipo y Roles Clave

Nombre | Rol en el Proyecto | Responsabilidad Clave en Pruebas
-- | -- | --
Carlos Peña | Líder de Pruebas / Coordinador | Coordinación general, Análisis de Resultados de Rendimiento (JMeter), Reporte final.
Felipe Gonzalez | Ingeniero de Pruebas | Diseño y Ejecución de Scripts JMeter (Módulos Críticos), Mantenimiento del Entorno de Pruebas.
Brayan Mendez | Analista Funcional Senior | Pruebas Funcionales (Módulo de Facturación/Ventas), Documentación de Casos de Prueba (UAT).
Alejandro Lea | Analista Funcional Junior | Pruebas de Integración (Transferencia de Datos a ERP), Reporte de Defectos (Severidad Baja/Media).
Alejandro Rudas | Ingeniero de DevOps/Infraestructura | Configuración del Entorno de Carga, Monitoreo de Servidores (CPU, RAM, DB) durante la ejecución de JMeter.

## 1. Alcance y Tipos de Pruebas

### A. Objetivos de la Prueba

* Verificar que el sistema soporta todos los procesos de negocio definidos en el alcance.
* Asegurar que las integraciones con sistemas externos son sólidas y no generan errores de datos.
* Confirmar que el rendimiento del sistema es adecuado para el volumen de usuarios y transacciones esperados, cumpliendo con los SLAs de tiempo de respuesta (especialmente bajo carga).
* Obtener la aprobación formal (Firma de UAT) de los usuarios clave.

### B. Tipos de Pruebas Incluidas

Tipo de Prueba | Descripción y Responsable | Estado de Inclusión
-- | -- | --
Pruebas Unitarias | Validación del código a nivel de componente/módulo individual. (Desarrolladores) | [Sí/No - Desarrolladores completadas]
Pruebas Funcionales | Verificación de que cada función cumple el requisito del negocio. (Brayan Mendez) | Sí
Pruebas de Integración | Asegurar que el flujo de datos entre módulos o sistemas externos funciona. (Alejandro Lea) | Sí
Pruebas de Rendimiento/Carga | Medir la respuesta del sistema bajo picos de usuarios o transacciones. (Felipe Gonzalez - Diseño/Ejecución JMeter, Carlos Peña - Análisis, Alejandro Rudas - Monitoreo) | Sí (Uso de JMeter)
Pruebas UAT (Aceptación de Usuario) | Validación del sistema por usuarios finales en escenarios de negocio reales. (Usuarios Clave) | Sí
Pruebas de Seguridad | Verificar permisos de acceso y protección de datos sensibles. (IT/Seguridad) | Sí

## 2. Estrategia de Prueba y Criterios de Aprobación

### A. Criterios de Prueba

Concepto | Descripción / Definición
-- | --
Suspensión de Pruebas | Si el 15% de los casos de prueba críticos (severidad Alta) fallan, la fase de pruebas se detiene hasta que se resuelvan los defectos. Cualquier defecto de severidad Alta en Rendimiento detiene la fase de carga.
Criterio de Inicio | El entorno de prueba debe ser estable, los datos de prueba cargados y las configuraciones iniciales completadas. Los scripts de JMeter deben estar validados funcionalmente.
Criterio de Finalización | El 95% de los casos de prueba funcionales debe ser aprobado. Ningún defecto de severidad Alta o Media debe quedar abierto. Todos los escenarios de carga deben cumplir el SLA de 90 percentil < 3.0 segundos.
Defecto (Bug) | Cualquier desviación del comportamiento esperado o del requisito documentado.

### B. Severidad de Defectos

Nivel | Descripción | Acción Requerida
-- | -- | --
Alta (Crítica) | Impide la ejecución de una función de negocio crítica o afecta gravemente el rendimiento. No hay solución temporal. | Resolución inmediata (Máx. 24 horas).
Media | El sistema funciona, pero con errores o con una solución alternativa complicada. | Resolución antes de la firma UAT.
Baja | Error cosmético, de formato o de documentación. | Resolución aplazable hasta la primera actualización (Patch).

## 3. Configuración Específica para Pruebas de Rendimiento (JMeter)

Concepto | Detalle | Responsable
-- | -- | --
Herramienta de Carga | Apache JMeter (versión 5.x o superior). | Felipe Gonzalez
Escenario de Prueba | Prueba de Carga Estándar: Simular 100 usuarios concurrentes accediendo al proceso de Consulta Masiva de Reporte e Inventario. | Felipe Gonzalez
Duración de la Prueba | 10 minutos de carga sostenida, con un RAMP-UP de 2 minutos. | Felipe Gonzalez
Objetivo de Rendimiento (SLA) | Tasa de Error: < 1%. Tiempos de Respuesta (90% Percentil): < 3.0 segundos. | Carlos Peña
Monitoreo de Infraestructura | Monitoreo de CPU, RAM, I/O de la base de datos y servidor de aplicación durante la ejecución de la prueba. | Alejandro Rudas

### Resultados de la Ejecución de JMeter (Referencia a index.html)

El dashboard de JMeter (index.html) generado a partir del archivo de resultados resultados.csv muestra que se realizó una prueba con las siguientes características:

* *Archivo Fuente:* "resultados.csv"
* *Hora de Inicio/Fin:* "11/30/25, 9:04 AM" (indica una prueba muy corta, lo cual debe ser ajustado a la duración estándar de 10 minutos para la prueba formal).
* *Conclusión Preliminar del Reporte (Basado en D-PERF-001):* El caso de prueba de rendimiento anterior (CP-PERF-001) *falló* con un tiempo de respuesta de *6.5 segundos* (superando el umbral de 5 segundos), lo que indica la necesidad de optimización de la Base de Datos. Este defecto debe ser validado y cerrado por *Carlos Peña* tras la nueva ejecución de la prueba de carga.

## 4. Matriz de Trazabilidad de Casos de Prueba (Ejemplo Actualizado)

ID Caso | Módulo | Proceso a Probar | Condiciones Iniciales | Resultado Esperado | Resultado Real | Aprobado (Sí/No) | ID Defecto (si aplica) | Probador
-- | -- | -- | -- | -- | -- | -- | -- | --
CP-INV-001 | Inventario | Recepción de Mercancía | Existe Orden de Compra (OC). | El inventario aumenta en la cantidad recibida. | OK. Inventario actualizado. | Sí | N/A | Brayan Mendez
CP-FAC-005 | Facturación | Creación de Factura a Crédito | Cliente con límite de crédito superado. | El sistema debe emitir una advertencia, pero permitir la factura (override). | Fallo: El sistema bloquea completamente la factura. | No | D-FAC-012 | Brayan Mendez
CP-INT-010 | Integración | Transferencia de Pagos al ERP | Pago registrado en el nuevo sistema. | El asiento contable debe aparecer en el ERP en menos de 5 minutos. | OK. Asiento contable verificado. | Sí | N/A | Alejandro Lea
CP-PERF-001 | Rendimiento | Consulta Masiva de Reporte (100 concurrentes - JMeter) | Script JMeter ejecutado correctamente por 10 min. | Tiempo de respuesta (90% Percentil) < 3.0 segundos. | 6.5 segundos. (Resultado Previo) | No | D-PERF-001 | Felipe Gonzalez / Carlos Peña
CP-XXX-XXX

## 5. Registro de Defectos (Defect Log)

ID Defecto | Fecha Reporte | Descripción del Defecto | Módulo Afectado | Severidad | responsable de la Corrección | Fecha Estimada de Solución | Estado
-- | -- | -- | -- | -- | -- | -- | --
D-FAC-012 | 05/06/2025 | El sistema bloquea las facturas a crédito si el límite se supera (el requisito es advertencia). | Facturación | Alta | Desarrollador A | 08/06/2025 | [Abierto/Resuelto/Cerrado]
D-PERF-001 | 06/06/2025 | El reporte de Inventario tarda demasiado al ejecutarse con 100 usuarios (6.5s). Se requiere optimización de la BD/Indexación. | Base de Datos/Rendimiento | Alta | DBA/Alejandro Rudas | 10/06/2025 | [Abierto/Resuelto/Cerrado]
D-INV-003 | 07/06/2025 | El logo de la empresa en el reporte de Stock aparece pixelado. | UI/Reporte | Baja | Desarrollador B | 15/06/2025 | [Abierto/Resuelto/Cerrado]
D-XXX-XXX
