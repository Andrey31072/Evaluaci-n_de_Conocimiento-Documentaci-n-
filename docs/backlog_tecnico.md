# Backlog Técnico - Estabilización de la Base de Datos

## Historias de Usuario Esenciales (HU)

**HU-001** (Done)
**Como** desarrollador
**Quiero** identificar y documentar los dominios funcionales del modelo
**Para** comprender la organización actual del proyecto.

**HU-002** (En progreso - Alta)
**Como** desarrollador
**Quiero** crear la estructura inicial del repositorio con carpetas separadas
**Para** tener clara separación entre código y documentación.

**HU-003** (Alta)
**Como** desarrollador
**Quiero** contenerizar PostgreSQL con Docker
**Para** levantar el ambiente local fácilmente.

**HU-004** (Alta)
**Como** desarrollador
**Quiero** integrar Liquibase al proyecto
**Para** versionar el DDL de forma controlada.

**HU-005** (Media)
**Como** desarrollador
**Quiero** separar el DDL en changelogs organizados por dominio funcional
**Para** cumplir con la regla de máximo un changelog por dominio.

**HU-006** (Media)
**Como** administrador de seguridad
**Quiero** roles y permisos diferenciados con trazabilidad completa
**Para** fortalecer la seguridad del sistema.

**HU-007** (Media)
**Como** desarrollador
**Quiero** un plan de datos de prueba con orden de inserción según dependencias
**Para** poblar la base de datos de forma consistente.

**HU-008** (Baja)
**Como** equipo
**Quiero** documentar todas las decisiones técnicas (ADRs) y seguimientos
**Para** mantener trazabilidad del proyecto.

**Priorización actual:** HU-002 -> HU-003 -> HU-004 -> HU-005