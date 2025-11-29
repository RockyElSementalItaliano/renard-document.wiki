## Plan de Migracion MySQL (Hostinger) -> Azure

### 📋 Resumen Ejecutivo

Aspecto | Detalle
-- | --
Origen | MySQL en Hostinger (phpMyAdmin dump)
Destino | Azure Database for MySQL Flexible Server
Base de Datos | renard_db
Compatibilidad | MySQL 8.x (mínima fricción)
Alternativa | Azure SQL Database (requiere conversión)

## 🗃️ Inventario de Base de Datos

### Tablas Principales Detectadas

Categoría | Tablas
-- | --
Configuración | categoria_menu, estado_mesa, estado_reservacion, estado_usuario
Operaciones | historial_reservacion, reservacion, mesa, ubicacion, zona
Productos | menu, producto, producto_menu, tipo_producto, qr_menu
Usuarios | usuario, perfil, rol, modulo, modulo_rol, permisos, permisos_modulo_rol
Sistema | restaurante, tipo_documento, usuarios_api

### Especificaciones Técnicas

* Charset: utf8mb4
* Collation: utf8mb4_general_ci
* Versión MySQL: 8.4.3
* Características: Índices, claves primarias/foráneas, constraints, AUTO_INCREMENT

## ⚙️ Requerimientos Previos

### ✅ Checklist de Preparación

Requisito | Estado | Responsable
-- | -- | --
Acceso a suscripción Azure con permisos | Pendiente | Administrador
IP(s) públicas o VPN configuradas | Pendiente | Redes
Backup del SQL dump verificado | Pendiente | DBA
Ventana de mantenimiento definida | Pendiente | Coordinador
Recursos Azure aprovisionados | Pendiente | Cloud Admin

## 🎯 Diseño Objetivo en Azure

### Configuración Recomendada

Parámetro | Valor Recomendado
-- | --
Servicio | Azure Database for MySQL Flexible Server
Región | Más cercana a la aplicación
SKU Mínimo | 2 vCores
Almacenamiento | Según tamaño de BD + crecimiento
Características | PITR habilitado, HA opcional
Parámetros | Ajustados según carga esperada

## 🔄 Plan de Migración Paso a Paso

### Fase 1: Preparación

```bash
-- Crear servidor en Azure
-- Configurar reglas de firewall
-- Establecer parámetros del servidor
```

### Fase 2: Pruebas en Staging

```bash
# Exportar desde origen
mysqldump -h hostinger_host -u usuario -p --single-transaction --routines --triggers --events --databases renard_db > renard_db.sql

# Limpiar dump (opcional)
mysqlpump -h hostinger_host -u usuario -p --skip-definer --databases renard_db > renard_db_pump.sql
```

### Fase 3: Migración

```bash
# Importar a Azure
mysql -h [azure-host] -u [usuario]@[servidor] -p < renard_db.sql
```

### Fase 4: Validación

* Verificar conteos de registros
* Probar funcionalidades críticas
* Validar integridad referencial

## 🛠️ Comandos de Migración

### Comandos Principales

Acción | Comando
-- | --
Exportar completo | mysqldump -h hostinger_host -u usuario -p --single-transaction --routines --triggers --events --databases renard_db > renard_db.sql
Exportar sin DEFINER | mysqlpump -h hostinger_host -u usuario -p --skip-definer --databases renard_db > renard_db_pump.sql
Importar a Azure | mysql -h [azure-host] -u [usuario]@[servidor] -p < renard_db.sql

## 🧪 Validaciones y Pruebas

### Checklist de Validación

Tipo de Prueba | Casos a Verificar
-- | --
Integridad de Datos | Conteos por tabla, checksums, relaciones foreign key
Funcionalidades | Login, reservas, menús, reportes
Rendimiento | Consultas críticas, tiempos de respuesta
Backup/Restore | Procedimiento de recuperación verificado

## ⚠️ Riesgos y Mitigaciones

### Matriz de Riesgos

Riesgo | Impacto | Mitigación
-- | -- | --
Unique keys en perfil | Medio | Revisar duplicados pre-migración
Contraseñas hash | Alto | No aplicar rehash, mantener algoritmo actual
Problemas de encoding | Medio | Verificar utf8mb4 en destino
Timeout en importación | Medio | Dividir dump en lotes si es necesario

## 🔙 Plan de Rollback

### Procedimiento de Contingencia

1. Mantener origen activo por 7 días post-migración
2. Reconfigurar aplicación para apuntar al origen anterior
3. Restaurar desde backup si hubo corrupción de datos
4. Comunicar a usuarios afectados

## ✅ Checklist Final de Migración

### Verificación Pre-Cierre

* Backup completo verificado en origen
* Instancia Azure creada y configurada
* Importación validada en entorno staging
* Pruebas funcionales completadas
* Procedimiento de cutover definido
* Monitoreo en Azure configurado
* Documentación actualizada
* Equipo notificado del cambio

## 📦 Entregables

1. Documentación completa del plan de migración
2. Scripts de migración (exportación/importación)
3. Checklists de validación
4. Procedimientos de rollback
5. Reporte post-migración
