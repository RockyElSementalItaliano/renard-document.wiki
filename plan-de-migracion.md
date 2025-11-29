= Plan de Migración MySQL (Hostinger) → Azure =

== 📋 Resumen Ejecutivo ==
{| class="wikitable"
|-
! Aspecto !! Detalle
|-
| '''Origen''' || MySQL en Hostinger (phpMyAdmin dump)
|-
| '''Destino''' || Azure Database for MySQL Flexible Server
|-
| '''Base de Datos''' || <code>renard_db</code>
|-
| '''Compatibilidad''' || MySQL 8.x (mínima fricción)
|-
| '''Alternativa''' || Azure SQL Database (requiere conversión)
|}

== 🗃️ Inventario de Base de Datos ==

=== Tablas Principales Detectadas ===
{| class="wikitable"
|-
! Categoría !! Tablas
|-
| '''Configuración''' || <code>categoria_menu</code>, <code>estado_mesa</code>, <code>estado_reservacion</code>, <code>estado_usuario</code>
|-
| '''Operaciones''' || <code>historial_reservacion</code>, <code>reservacion</code>, <code>mesa</code>, <code>ubicacion</code>, <code>zona</code>
|-
| '''Productos''' || <code>menu</code>, <code>producto</code>, <code>producto_menu</code>, <code>tipo_producto</code>, <code>qr_menu</code>
|-
| '''Usuarios''' || <code>usuario</code>, <code>perfil</code>, <code>rol</code>, <code>modulo</code>, <code>modulo_rol</code>, <code>permisos</code>, <code>permisos_modulo_rol</code>
|-
| '''Sistema''' || <code>restaurante</code>, <code>tipo_documento</code>, <code>usuarios_api</code>
|}

=== Especificaciones Técnicas ===
* '''Charset''': <code>utf8mb4</code>
* '''Collation''': <code>utf8mb4_general_ci</code>
* '''Versión MySQL''': 8.4.3
* '''Características''': Índices, claves primarias/foráneas, constraints, AUTO_INCREMENT

== ⚙️ Requerimientos Previos ==

=== ✅ Checklist de Preparación ===
{| class="wikitable"
|-
! Requisito !! Estado !! Responsable
|-
| Acceso a suscripción Azure con permisos || Pendiente || Administrador
|-
| IP(s) públicas o VPN configuradas || Pendiente || Redes
|-
| Backup del SQL dump verificado || Pendiente || DBA
|-
| Ventana de mantenimiento definida || Pendiente || Coordinador
|-
| Recursos Azure aprovisionados || Pendiente || Cloud Admin
|}

== 🎯 Diseño Objetivo en Azure ==

=== Configuración Recomendada ===
{| class="wikitable"
|-
! Parámetro !! Valor Recomendado
|-
| '''Servicio''' || Azure Database for MySQL Flexible Server
|-
| '''Región''' || Más cercana a la aplicación
|-
| '''SKU Mínimo''' || 2 vCores
|-
| '''Almacenamiento''' || Según tamaño de BD + crecimiento
|-
| '''Características''' || PITR habilitado, HA opcional
|-
| '''Parámetros''' || Ajustados según carga esperada
|}

== 🔄 Plan de Migración Paso a Paso ==

=== Fase 1: Preparación ===
<syntaxhighlight lang="sql">
-- Crear servidor en Azure
-- Configurar reglas de firewall
-- Establecer parámetros del servidor
</syntaxhighlight>

=== Fase 2: Pruebas en Staging ===
<syntaxhighlight lang="bash">
# Exportar desde origen
mysqldump -h hostinger_host -u usuario -p --single-transaction --routines --triggers --events --databases renard_db > renard_db.sql

# Limpiar dump (opcional)
mysqlpump -h hostinger_host -u usuario -p --skip-definer --databases renard_db > renard_db_pump.sql
</syntaxhighlight>

=== Fase 3: Migración ===
<syntaxhighlight lang="bash">
# Importar a Azure
mysql -h [azure-host] -u [usuario]@[servidor] -p < renard_db.sql
</syntaxhighlight>

=== Fase 4: Validación ===
* Verificar conteos de registros
* Probar funcionalidades críticas
* Validar integridad referencial

== 🛠️ Comandos de Migración ==

=== Comandos Principales ===
{| class="wikitable"
|-
! Acción !! Comando
|-
| '''Exportar completo''' || <code>mysqldump -h hostinger_host -u usuario -p --single-transaction --routines --triggers --events --databases renard_db > renard_db.sql</code>
|-
| '''Exportar sin DEFINER''' || <code>mysqlpump -h hostinger_host -u usuario -p --skip-definer --databases renard_db > renard_db_pump.sql</code>
|-
| '''Importar a Azure''' || <code>mysql -h [azure-host] -u [usuario]@[servidor] -p < renard_db.sql</code>
|}

== 🧪 Validaciones y Pruebas ==

=== Checklist de Validación ===
{| class="wikitable"
|-
! Tipo de Prueba !! Casos a Verificar
|-
| '''Integridad de Datos''' || Conteos por tabla, checksums, relaciones foreign key
|-
| '''Funcionalidades''' || Login, reservas, menús, reportes
|-
| '''Rendimiento''' || Consultas críticas, tiempos de respuesta
|-
| '''Backup/Restore''' || Procedimiento de recuperación verificado
|}

== ⚠️ Riesgos y Mitigaciones ==

=== Matriz de Riesgos ===
{| class="wikitable"
|-
! Riesgo !! Impacto !! Mitigación
|-
| '''Unique keys en perfil''' || Medio || Revisar duplicados pre-migración
|-
| '''Contraseñas hash''' || Alto || No aplicar rehash, mantener algoritmo actual
|-
| '''Problemas de encoding''' || Medio || Verificar utf8mb4 en destino
|-
| '''Timeout en importación''' || Medio || Dividir dump en lotes si es necesario
|}

== 🔙 Plan de Rollback ==

=== Procedimiento de Contingencia ===
# Mantener origen activo por 7 días post-migración
# Reconfigurar aplicación para apuntar al origen anterior
# Restaurar desde backup si hubo corrupción de datos
# Comunicar a usuarios afectados

== ✅ Checklist Final de Migración ==

=== Verificación Pre-Cierre ===
* [ ] Backup completo verificado en origen
* [ ] Instancia Azure creada y configurada
* [ ] Importación validada en entorno staging
* [ ] Pruebas funcionales completadas
* [ ] Procedimiento de cutover definido
* [ ] Monitoreo en Azure configurado
* [ ] Documentación actualizada
* [ ] Equipo notificado del cambio

== 📦 Entregables ==
# Documentación completa del plan de migración
# Scripts de migración (exportación/importación)
# Checklists de validación
# Procedimientos de rollback
# Reporte post-migración

[[Category:Base de Datos]]
[[Category:Azure]]
[[Category:Migración]]