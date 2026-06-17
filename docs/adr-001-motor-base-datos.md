# ADR-001: Elección de PostgreSQL como Motor de Base de Datos Relacional

* **Estado:** Aceptado
* **Fecha:** 2026-06-17
* **Decisores:** Acosta Aldana, Meza Silvina, Vega Micaela
* **Relacionado:** Project.md (Sección 5 - Restricciones)

## Contexto
El sistema de gestión de eventos académicos requiere almacenar información altamente estructurada y vinculada de manera estricta entre sí. Módulos como la inscripción de participantes (Spec 02), la acreditación (Spec 04) y la posterior emisión de certificados (Spec 05) dependen directamente de la consistencia de los datos. Como restricción técnica definida en el documento rector `Project.md`, se estipula que la base de datos debe ser obligatoriamente relacional y cumplir con integridad referencial, soportando una concurrencia mínima de 1000 usuarios distribuidos.

## Decisión
Se decide adoptar **PostgreSQL (versión 15 o superior)** como el sistema de gestión de bases de datos relacionales (RDBMS) oficial del proyecto. 
* **Alcance:** Cubre la persistencia de todas las entidades del negocio (Eventos, Usuarios, Inscripciones, Acreditaciones, Roles y Certificados). No cubre configuraciones de almacenamiento de objetos binarios (los archivos PDF estáticos se delegan a un servicio en la nube como S3).

## Alternativas consideradas

### Opción A: PostgreSQL
* **Pros:** Excelente soporte para restricciones de integridad referencial complejas, alto rendimiento bajo concurrencia mediante aislamiento transaccional MVCC, soporte nativo para tipos de datos JSONB en caso de requerir extensibilidad flexible, y es de código abierto con una comunidad robusta.
* **Contras:** Requiere una curva de configuración y tuning de rendimiento ligeramente superior en comparación con alternativas más ligeras.

### Opción B: MySQL / MariaDB
* **Pros:** Amplia adopción, facilidad de uso e instalación ágil en entornos de desarrollo locales.
* **Contras:** Menor optimización nativa para consultas concurrentes de agregación masiva (requeridas en la Spec 06 de Informes) y manejo de transacciones complejas menos estricto que PostgreSQL ante alta carga.

## Consecuencias
* **Beneficios esperados:** Garantía absoluta del cumplimiento de la integridad referencial (no se emitirán certificados a usuarios no acreditados). Capacidad nativa para escalar de forma eficiente mediante indexación avanzada (B-Tree) en los campos de búsqueda frecuentes (DNI, Email).
* **Costos o riesgos que se aceptan:** Mayor consumo de recursos de memoria en el entorno de desarrollo local (mitigado mediante el aislamiento en contenedores Docker).
* **Impacto en operación y equipo:** El equipo de desarrollo debe estandarizar el uso de migraciones SQL para mantener la sincronización de las tablas de datos de forma colaborativa.

## Plan de implementación
1. Escribir los scripts de inicialización DDL (Data Definition Language) de las tablas base.
2. Configurar la imagen oficial de `postgres:15-alpine` dentro del orquestador del entorno de desarrollo local (`docker-compose.yml`).
3. Validar la conectividad del backend con el pool de conexiones de la base de datos.

## Dependencias
* Entorno de contenedores Docker configurado localmente.

## Métrica de éxito
El motor debe procesar transacciones concurrentes de inscripción manteniendo los tiempos de respuesta del servidor por debajo de los 200ms por petición.

## Triggers de revisión
* Necesidad ineludible de migrar hacia un esquema NoSQL global debido a un cambio drástico en las reglas de negocio institucionales.
* Fecha sugerida de revisión: Al finalizar la fase de pruebas de integración de datos (2026-08-15).