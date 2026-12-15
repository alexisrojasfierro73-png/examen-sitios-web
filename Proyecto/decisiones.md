# Decisiones — Lienzo Vivo

## ⭐ Mi tema (destacado)

* *Camino elegido:* Camino 1 — Tema de WordPress descargado.
* *Tema seleccionado:* *Twenty Twenty-Four*
* *Origen y enlace:* Repositorio oficial de WordPress ([https://wordpress.org/themes/twentytwentyfour/](https://wordpress.org/themes/twentytwentyfour/)).
* *Licencia y costo:* Tema oficial de WordPress gratuito (GPLv2 o posterior).
* *Versión y compatibilidad:* Versión oficial vigente en WordPress 6.9 / probada hasta la última versión de WordPress (compatible desde WordPress 6.4+ y PHP 7.2.24+, recomendado PHP 8.0+).
* *Soporte funcional:* Compatible con edición completa del sitio por bloques (Full Site Editing), galería de imágenes sobre amplitud, diseño adaptable a celulares y formularios mediante Forminator, sin depender de constructores pesados de pago.
* *Justificación:* Elegí Twenty Twenty-Four porque es un tema oficial, liviano y rápido en entornos gratuitos como InfinityFree, lo que permite mantener alto puntaje en Lighthouse sin cargar scripts innecesarios. Sus bloques permiten replicar la estructura y minimalismo del prototipo de Stitch con una imagen limpia del proyecto, secciones bien definidas y llamada a la acción directa hacia la página Contáctanos, logrando una identidad visual cálida y artística ideal para pinturas de Lienzo Vivo.
* *Coherencia con producción:* Confirmado como tema activo en [https://lienzovivo.infinityfree.me](https://lienzovivo.infinityfree.me) en el entorno superior e instalado y configurado en el entorno final.

---

## ⭐ Extra para el 7.0 — Galería de obras de Lienzo Vivo

* *Mejora implementada:* Incorporación de una galería visual de pinturas en óleo y acrílico con vista ampliada al hacer clic y textos alternativos descriptivos en cada imagen.
* *Por qué es importante para el emprendimiento:* Al tratarse de un emprendimiento de arte hecho a mano y cuadros por encargo personalizado, los clientes necesitan apreciar el estilo, los trazos y el acabado real de las obras antes de solicitar una cotización. La galería funciona como portafolio visual sin saturar el menú y cuidando de no afectar la velocidad de carga.

---

## 1. Plugins

| Plugin | Funcionalidad que resuelve | Tipo (gratis / de pago) y qué incluye la versión gratis | Versión de WordPress compatible | ¿Reemplaza una tarea propia del tema? | Enlace a su ficha en wordpress.org |
| :--- | :--- | :--- | :--- | :--- | :--- |
| *Yoast SEO* (Obligatorio) | Optimización para motores de búsqueda (SEO), análisis de legibilidad y generación de sitemaps XML. | *Gratis:* Análisis básico de SEO, optimización de palabras clave y generación de sitemaps XML. | 6.4 o superior | Sí | [Yoast SEO en WordPress.org](https://wordpress.org/plugins/wordpress-seo/) |
| *Forminator* (Obligatorio) | Creación de formularios interactivos de contacto y formularios de cotización para solicitudes de encargos. | *Gratis:* Formularios de contacto ilimitados, campos personalizados, validación de entradas y notificaciones por correo. | 6.4 o superior | Sí | [Forminator en WordPress.org](https://wordpress.org/plugins/forminator/) |
| *All-in-One WP Migration* (Obligatorio) | Exportación e importación de la base de datos, archivos, temas y plugins completos para migración. | *Gratis:* Respaldo y exportación completa del sitio de tamaño estándar (.wpress). | 6.4 o superior | Sí | [All-in-One WP Migration](https://wordpress.org/plugins/all-in-one-wp-migration/) |
| *Loginizer* | Protección contra ataques de fuerza bruta limitando los intentos fallidos de inicio de sesión. | *Gratis:* Bloqueo automático de IP tras superar los intentos fallidos de acceso y registro básico. | 6.4 o superior | Sí | [Loginizer en WordPress.org](https://wordpress.org/plugins/loginizer/) |
| *W3 Total Cache* | Optimización del rendimiento web mediante almacenamiento en caché y compresión de archivos. | *Gratis:* Caché de páginas, objetos, de navegador y optimización básica de tiempos de carga. | 6.4 o superior | Sí | [W3 Total Cache en WordPress.org](https://wordpress.org/plugins/w3-total-cache/) |

---

## 2. Páginas del sitio

1. *Inicio (Obligatoria):* Presenta la propuesta de valor principal de "Lienzo Vivo" ("Arte hecho a mano que da vida a tus espacios"), muestra ejemplos destacados de cuadros, servicios y un llamado a la acción directo para cotizar.
2. *Contacto (Contáctanos) (Obligatoria):* Permite a los clientes enviar solicitudes de encargos personalizados, medidas y consultas de forma directa mediante un formulario.
3. *Nosotros (La Artista):* Cuenta la historia familiar del emprendimiento, la pasión por la pintura al óleo y el carácter artesanal detrás de cada obra creada.
4. *Taller:* Explica paso a paso el proceso creativo, reflexiones sobre el arte y el cuidado en la elaboración de la pintura de la artista.
5. *Galería de Obras:* Muestra una recopilación visual de cuadros originales y encargos terminados en óleo y acrílico.
6. *Política de Privacidad y Política de Cookies (Obligatorias):* Páginas legales publicadas y enlazadas en el pie de página del sitio.

---

## 3. Plan B (Gestión de Riesgos)

| Riesgo identificado | Qué haríamos en cada caso | Cómo lo mitigamos desde el principio | Qué hacemos si pasa durante la evaluación |
| :--- | :--- | :--- | :--- |
| *1. Fallo o lentitud en el hosting gratuito (InfinityFree)* | Realizar respaldos completos periódicos con *All-in-One WP Migration* y conservar el paquete .wpress en nuestro repositorio y nube. | El sitio está montado y probado funcionalmente en LocalWP como respaldo espejo idéntico. | Si el sitio presenta errores de servidor (500/503) o tiempo de inactividad superior a 12 horas, levantamos el entorno local para demostrar funcionamiento. |
| *2. Conflicto o error de actualización en plugins o tema* | Desactivar el plugin conflictivo desde el panel de WordPress (o renombrar su carpeta por FTP) y mantener activos únicamente los plugins esenciales. | Evitamos instalar plugins innecesarios y probamos cada cambio antes de subirlo a producción. | Si el servidor o actualizar un plugin deja la página en blanco, se restaura el respaldo .wpress en menos de 10 minutos. |
| *3. Fallo en el envío de correos del formulario de contacto* | Configurar autenticación SMTP o revisar de forma periódica el correo destinado directo y avisos internos de Lienzo Vivo en la página Contáctanos. | Verificar que los envíos queden almacenados en la base de datos interna de Forminator. | Si los mensajes no llegan a la bandeja de entrada, se muestran directamente desde los registros almacenados de Forminator en el panel de WordPress. |
