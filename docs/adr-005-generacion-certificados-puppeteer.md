# ADR-005: Adopción de Puppeteer para la Generación Dinámica de Certificados en PDF

* **Estado:** Aceptado
* **Fecha:** 2026-06-17
* **Decisores:** Acosta Aldana, Meza Silvina, Vega Micaela
* **Relacionado:** Spec 05 (Emisión de Certificados)

## Contexto
El módulo de Certificados (Spec 05) exige emitir comprobantes digitales oficiales en formato PDF con diseños personalizados, incluyendo tipografía institucional, logotipos de la UNaM y un código único de verificación en base de datos. Necesitamos una herramienta que permita maquetar los diplomas usando estándares web modernos de diseño de forma flexible sin obligar al equipo a dibujar los vectores por coordenadas manuales.

## Decisión
Se decide utilizar **Puppeteer** para renderizar plantillas estructuradas en HTML/CSS directamente a archivos binarios PDF vectoriales de alta calidad.
* **Alcance:** Afecta exclusivamente al flujo de renderizado y exportación de diplomas de asistencia y aprobación de la Spec 05.

## Alternativas consideradas

### Opción A: Puppeteer (Headless Chrome)
* **Pros:** Permite diseñar los certificados usando HTML y CSS nativo (incluyendo flexbox, grid y fuentes externas). La fidelidad visual entre la previsualización web y el PDF final impreso es del 100%.
* **Contras:** Requiere descargar y ejecutar una instancia de navegador ligero en segundo plano en el servidor, consumiendo un volumen considerable de memoria RAM por cada proceso abierto.

### Opción B: Librerías programáticas tradicionales (ej: PDFKit)
* **Pros:** Extremadamente ligeras en consumo de memoria del servidor, procesamiento veloz del stream de datos.
* **Contras:** El diseño se realiza mediante coordenadas cartesianas estrictas escritas puramente en JavaScript (`doc.text('Texto', 10, 50)`), haciendo que cualquier cambio estético o de diseño del diploma sea extremadamente tedioso e ineficiente de codificar.

## Consecuencias
* **Beneficios esperados:** Maquetación veloz y estética profesional alineada a las historias de usuario de los diplomas.
* **Costos o riesgos que se aceptan:** Alto consumo de recursos en el servidor bajo escenarios de alta demanda concurrente (resuelto mediante el procesamiento diferido asíncrono).
* **Impacto en operación y equipo:** El equipo de desarrollo puede delegar el diseño estético del diploma a un flujo común de diseño web HTML.

## Plan de implementación
1. Diseñar el layout base en formato HTML/CSS con marcadores de posición dinámicos (Ej: `{{nombre_participante}}`).
2. Configurar la inicialización de Puppeteer con las banderas `--no-sandbox` necesarias para correr de manera aislada dentro de contenedores de Linux.
3. Implementar el servicio encargado de inyectar los datos del usuario acreditado y guardar el buffer del PDF resultante.

## Dependencias
* Paquetes del sistema operativo cargados en la imagen Docker base para dar soporte al motor de Chromium.

## Métrica de éxito
Generación e impresión correcta de un certificado PDF con código único de validación en un tiempo de procesamiento aislado menor a 1.5 segundos.

## Triggers de revisión
* Incompatibilidad de las dependencias binarias de Chromium con las restricciones del entorno de despliegue final en la nube.
* Fecha sugerida de revisión: Al finalizar el diseño del layout del diploma (2026-07-15).