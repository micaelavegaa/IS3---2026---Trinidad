# ADR-002: Autenticación Segura Mediante Cookies HttpOnly y Refresh Tokens Rotativos

* **Estado:** Propuesto
* **Fecha:** 2026-06-17
* **Decisores:** Acosta Aldana, Meza Silvina, Vega Micaela
* **Relacionado:** Spec 03 (Gestión de Roles), Riesgos.md (R1 - Token Hijacking)

## Contexto
Durante el análisis de riesgos del módulo transversal de Gestión de Roles (Spec 03), se identificó la vulnerabilidad crítica *R1: Secuestro de Objetivos del Agente (Token Hijacking)* con un nivel de exposición de impacto "Catastrófico" (Valor 15). Si un atacante logra interceptar u obtener acceso de lectura al JSON Web Token (JWT) de un usuario con rol "Organizador" debido a un almacenamiento inseguro en el cliente (como `localStorage`), podría comprometer la integridad de toda la plataforma, alterando eventos o escalando privilegios ilícitamente. El sistema debe garantizar la protección de la sesión cumpliendo con los estándares OWASP y la Ley 25.326 de Protección de Datos Personales.

## Decisión
Se decide implementar un mecanismo de autenticación basado en **JWT dual (Access Token de corta duración + Refresh Token rotativo)**, donde el almacenamiento en el cliente se realizará de forma mandatoria mediante **Cookies con atributos HttpOnly, Secure y SameSite=Strict**.
* **Alcance:** Aplica a todo el flujo de inicio de sesión, persistencia y validación de las sesiones de usuarios en el Frontend y Backend. No cubre los mecanismos de federación de identidades externas (OAuth2) en esta fase.

## Alternativas consideradas

### Opción A: Almacenamiento de JWT en Cookies HttpOnly + Refresh Tokens
* **Pros:** Bloquea por completo el acceso al token mediante código JavaScript del lado del cliente, neutralizando ataques de robo de sesión vía Cross-Site Scripting (XSS). Los tokens de refresco garantizan que el Access Token expire rápido (15 minutos) minimizando la ventana de exposición.
* **Contras:** Introduce complejidad técnica en el manejo de peticiones de origen cruzado (CORS) y requiere lógica adicional en el Backend para gestionar la rotación de los tokens de refresco.

### Opción B: Almacenamiento tradicional en LocalStorage / SessionStorage
* **Pros:** Sencillo de implementar en el Frontend; basta con incluir el token manualmente en los headers de autorización (`Authorization: Bearer <token>`) en cada petición HTTP.
* **Contras:** Vulnerabilidad crítica ante ataques XSS. Cualquier script malicioso inyectado o dependencia comprometida de terceros tendría acceso inmediato y completo al token del Organizador.

## Consecuencias
* **Beneficios esperados:** Mitigación directa del riesgo de Token Hijacking identificado en el TP4, asegurando el perímetro lógico de la Spec 03. Cumplimiento estricto de las recomendaciones de seguridad OWASP.
* **Costos o riesgos que se aceptan:** Mayor sobrecarga de procesamiento en el Backend para validar y rotar los Refresh Tokens en la base de datos o caché.
* **Impacto en operación y equipo:** El equipo de Frontend debe adaptar las llamadas de la API para permitir el envío automático de credenciales (`withCredentials: true`).

## Plan de implementación
1. Modificar el endpoint de Login en el Backend para que inyecte el `access_token` en los headers de la cookie de respuesta.
2. Configurar los atributos de la cookie: `httpOnly: true`, `secure: true` (requiere HTTPS) y `sameSite: 'strict'`.
3. Desarrollar el endpoint `/api/auth/refresh` encargado de validar el token de refresco y emitir un nuevo par inmutable de credenciales.

## Dependencias
* Spec 03 (Gestión de Roles) y Middleware de Rutas Protegidas en funcionamiento.

## Métrica de éxito
Bloqueo absoluto de cualquier intento de lectura del token desde la consola del desarrollador web utilizando el comando `document.cookie` o `localStorage.getItem()`.

## Triggers de revisión
* Detección de vulnerabilidades de falsificación de peticiones en sitios cruzados (CSRF) que superen las barreras del atributo SameSite.
* Fecha sugerida de revisión: Al iniciar la fase de auditoría de seguridad del MVP (2026-09-01).