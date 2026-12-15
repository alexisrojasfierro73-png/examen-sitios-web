# Lienzo Vivo - Sitio WordPress

* *Sitio en producción:* https://lienzovivo.infinityfree.me
* *Prototipo en Stitch:* https://stitch.withgoogle.com/projects/427252434974643961
* *Autora:* Johana Rojas - Sección 014-D
* *Entrega de examen:* 16 de diciembre de 2026

## Contexto del proyecto

Lienzo Vivo es un emprendimiento familiar dedicado a la pintura artística hecha a mano en óleo y acrílico, especializado en cuadros por encargo personalizado (mascotas, paisajes y retratos) y venta de obras originales. El sitio presenta la propuesta de valor, la historia de la artista, métodos del taller, galería visual de obras, formulario de contacto y cotización, y las páginas legales de privacidad y cookies enlazadas en el pie de página.

## Camino y tema seleccionado

* *Camino:* Camino 1 (tema de WordPress descargado).
* *Tema activo:* *Twenty Twenty-Four* — tema oficial gratuito de WordPress basado en edición completa del sitio por bloques (Full Site Editing), licencia GPLv2 o posterior, compatible con WordPress 6.4+ y PHP 7.2.24+ (recomendado PHP 8.0+).

## Respaldo y migración del sitio

Para respaldar el sitio completo y moverlo entre entorno local y producción (https://lienzovivo.infinityfree.me) se utiliza el plugin *All-in-One WP Migration and Backup*.

* *Archivo de copia de seguridad (.wpress):* [Agregar aquí el enlace público de Google Drive o ruta al archivo .wpress]
* *Qué incluye:* Base de datos completa, páginas, entradas del blog, medios, tema Twenty Twenty-Four, plugins instalados y biblioteca de medios.

### Pasos para restaurar en otro servidor
1. Instalar WordPress limpio con PHP 7.4+ (recomendado 8.0+) y base de datos MySQL/MariaDB.
2. Instalar y activar el plugin *All-in-One WP Migration and Backup* junto con el tema oficial *Twenty Twenty-Four*.
3. Ir a *All-in-One WP Migration > Importar* y cargar el archivo .wpress extraído arriba.
4. Entrar a *Ajustes > Enlaces permanentes* y guardar los cambios dos veces para regenerar las rutas internas.

## Plugins activos

| Plugin | Uso en el sitio | Tipo |
| :--- | :--- | :--- |
| *Yoast SEO* | SEO básico, títulos, meta descripciones y mapas del sitio XML | Gratis |
| *Forminator* | Formulario de contacto y cotizaciones en la sección Contáctanos | Gratis |
| *All-in-One WP Migration and Backup* | Respaldo y migración del sitio completo (.wpress) | Gratis |
| *Loginizer* | Protección contra ataques de fuerza bruta | Gratis |
| *W3 Total Cache* | Caché y optimización de tiempos de carga | Gratis |

## Estructura del proyecto en el repositorio

* proyecto/decisiones.md — Camino elegido, tema elegido, justificación, planificación y mejora extra del proyecto.
* proyecto/examen.md — Comparación con el prototipo de Stitch, pantallazos en local y producción, resultado de Lighthouse en móvil y reflexión final.
* proyecto/lighthouse.md — Detalle de medición Lighthouse en producción y optimizaciones aplicadas.
* proyecto/prompts/ — Registro del contexto, prompts por etapas, respuestas de la IA y correcciones realizadas durante la construcción (00-contexto.md, 01-home.md, 02-imagenes.md, 03-politicas.md).
* proyecto/img/ — Capturas de pantalla organizadas del prototipo, local, producción y Lighthouse.

## Uso de IA

Utilicé ChatGPT como apoyo para estructurar la documentación técnica en Markdown, redactar textos y políticas ajustadas a las funciones reales del sitio, y guiar ajustes de configuración y bloques en WordPress, ordenando, corrigiendo y adaptando manualmente cada propuesta según el comportamiento real del sitio.
