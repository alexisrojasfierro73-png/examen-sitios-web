# Lienzo Vivo · Sitio WordPress

* **Sitio en producción:** https://lienzovivo.infinityfree.me
* **Prototipo en Stitch:** https://stitch.google.com/projects/4272232486545442662
* **Autora:** Johana Rojas · Sección 01-D
* **Entrega de examen:** 16 de diciembre de 2026

## Contexto del proyecto

**Lienzo Vivo** es un emprendimiento familiar dedicado a la pintura artística hecha a mano en óleo y acrílico, especializado en cuadros por encargo personalizado (mascotas, paisajes y retratos) y venta de obras originales. El sitio presenta la propuesta del taller, la historia de la artista, entradas del blog, galería visual de obras, formulario de contacto y cotización, y las páginas legales de privacidad y cookies enlazadas en el pie de página.

## Camino y tema seleccionado

* **Camino:** Camino 1 (tema de WordPress descargado).
* **Tema activo:** [Twenty Twenty-Five](https://es.wordpress.org/themes/twentytwentyfive/) — tema oficial gratuito de WordPress basado en edición completa del sitio por bloques (Full Site Editing), licencia GPLv2 o posterior, compatible con WordPress 6.4+ y PHP 7.2.24+ (recomendado PHP 8.0+).

## Respaldo y migración del sitio

Para respaldar el sitio completo y moverlo entre entorno local y producción (`https://lienzovivo.infinityfree.me`) se utiliza el plugin **All-in-One WP Migration and Backup**:

* **Archivo de copia de seguridad (`.wpress`):** [Descargar respaldo de Lienzo Vivo en Google Drive](https://drive.google.com/file/d/1SDPU9tjMiheyV1PvIOmNkWGqKwqufzrW/view?usp=sharing)
* **Qué incluye:** Base de datos completa, páginas, entradas del blog, menús, tema **Twenty Twenty-Five**, plugins instalados y biblioteca de medios.

### Pasos para restaurar en otro servidor
1. Instalar WordPress limpio con PHP 7.4+ (recomendado 8.0+) y base de datos MySQL/MariaDB.
2. Instalar y activar el plugin **All-in-One WP Migration and Backup** junto con el tema oficial **Twenty Twenty-Five**.
3. Ir a *All-in-One WP Migration > Importar* y cargar el archivo `.wpress` enlazado arriba.
4. Entrar a *Ajustes > Enlaces permanentes* y guardar los cambios dos veces para regenerar las rutas internas.

## Plugins activos

| Plugin | Uso en el sitio | Tipo |
| :--- | :--- | :--- |
| Yoast SEO | SEO básico, títulos, meta descripciones y mapas del sitio XML | Gratis |
| Forminator | Formulario de contacto y cotizaciones en la sección *Contactame* | Gratis |
| All-in-One WP Migration and Backup | Respaldo y migración del sitio completo (`.wpress`) | Gratis |
| Loginizer | Protección contra intentos de inicio de sesión por fuerza bruta | Gratis |
| W3 Total Cache | Caché y optimización de tiempos de carga | Gratis |

## Estructura del proyecto en el repositorio

* `proyecto/decisiones.md`: decisión destacada del tema, camino elegido, justificación, planificación y mejora extra del proyecto.
* `proyecto/examen.md`: comparativa con el prototipo de Stitch, pantallazos en Local y producción, medición de Lighthouse en móvil y reflexión final.
* `proyecto/prompts/`: registro del contexto, prompts por etapas, respuestas de la IA y correcciones realizadas durante la construcción (`00-contexto.md`, `01-home.md`, `02-imagenes.md`, `03-politicas.md`).
* `proyecto/lighthouse.md`: análisis de rendimiento con Lighthouse sobre la URL de producción.
* `proyecto/plan-de-continuidad.md`: proyección de mejoras para la Etapa 2 del sitio.

## Uso de IA

Utilicé **Gemini** como apoyo para estructurar la documentación técnica en Markdown, redactar textos y políticas ajustadas a las funciones reales del sitio, y guiar ajustes de configuración y bloques en WordPress, revisando, corrigiendo y adaptando manualmente cada propuesta según el comportamiento real del sitio.
```[cite: 1, 2, 3, 4, 5, 6]

---

### 2. Archivo: `proyecto/decisiones.md`

```markdown
# Decisiones - Lienzo Vivo

## ⭐ Mi tema (destacado)

* **Camino elegido:** Camino 1 — Tema de WordPress descargado.
* **Tema seleccionado:** Twenty Twenty-Five
* **Origen y enlace:** Repositorio oficial de WordPress ([Twenty Twenty-Five en WordPress.org](https://wordpress.org/themes/twentytwentyfive/)).
* **Licencia y costo:** Gratis (tema oficial de WordPress, licencia GPLv2 o posterior).
* **Versión y compatibilidad:** Versión oficial vigente en WordPress 6.9 / probado hasta la última versión de WordPress (compatible desde WordPress 6.4+ y PHP 7.2.24+, recomendado PHP 8.0+).
* **Soporte funcional:** Compatible con edición completa del sitio por bloques (Full Site Editing), galería de imágenes nativa ampliable, diseño adaptable a celulares y formularios mediante Forminator, sin depender de constructores visuales ni plugins de pago.
* **Justificación:** Elegí **Twenty Twenty-Five** porque es un tema oficial, liviano y estable en el hosting gratuito InfinityFree, lo que permite mantener altos puntajes en Lighthouse. Su editor por bloques me facilita replicar la estructura y contenidos de mi prototipo de Stitch (hero con imagen propia, presentación del taller, servicios y llamado a la acción), manteniendo una lectura cómoda, buen contraste y una galería clara para mostrar las pinturas de **Lienzo Vivo**.
* **Coherencia con producción:** Confirmado como tema activo en `https://lienzovivo.infinityfree.me` (sin cambios respecto a la Sumativa 2, consolidando su configuración para el examen final).

## ⭐ Extra para el 7,0 — Galería de obras de Lienzo Vivo

* **Decisión:** Incorporación de una galería visual de pinturas en óleo y acrílico con vista ampliada al hacer clic y textos alternativos descriptivos.
* **Por qué es importante para el emprendimiento:** Al tratarse de un emprendimiento de arte hecho a mano y cuadros por encargo personalizado, los clientes necesitan apreciar el estilo, los trazos y el acabado real de las obras antes de solicitar una cotización. La galería funciona como portafolio visual en escritorio y celular sin afectar la velocidad de carga.

---

## 1. Plugins 

| Plugin | Funcionalidad que resuelve | Tipo (Gratis / De pago) y qué incluye la versión gratis | Versión de WordPress compatible ("Probado hasta") | ¿Funciona con tema propio (custom)? | Enlace a la ficha en WordPress.org |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Yoast SEO** *(Obligatorio)* | Optimización para motores de búsqueda (SEO), análisis de contenido y mapas de sitio XML. | **Gratis:** Análisis básico de SEO, optimización de palabras clave y metadatos sociales. | 6.4 o superior | Sí | [Yoast SEO en WordPress.org](https://wordpress.org/plugins/wordpress-seo/) |
| **Forminator** *(Obligatorio)* | Creación de formularios avanzados, encuestas y formularios de contacto para cotizaciones de cuadros. | **Gratis:** Formularios de contacto ilimitados con campos de arrastrar y soltar, subida de archivos e integraciones básicas con pagos. | 6.4 o superior | Sí | [Forminator en WordPress.org](https://wordpress.org/plugins/forminator/) |
| **All-in-One WP Migration and Backup** | Exportación e importación de la base de datos, archivos multimedia y temas completos para copias de seguridad. | **Gratis:** Respaldo y exportación completa del sitio de cualquier tamaño con un solo clic. | 6.4 o superior | Sí | [All-in-One WP Migration en WordPress.org](https://wordpress.org/plugins/all-in-one-wp-migration/) |
| **Loginizer** | Protección contra ataques de fuerza bruta limitando los intentos fallidos de inicio de sesión por IP. | **Gratis:** Bloqueo automático de IP tras rebasar los intentos permitidos y gestión de listas blancas/negras. | 6.4 o superior | Sí | [Loginizer en WordPress.org](https://wordpress.org/plugins/loginizer/) |
| **W3 Total Cache** | Optimización del rendimiento web, almacenamiento en caché de páginas y reducción de tiempos de carga. | **Gratis:** Caché de página, de objetos, de navegador y optimización básica de rendimiento web. | 6.4 o superior | Sí | [W3 Total Cache en WordPress.org](https://wordpress.org/plugins/w3-total-cache/) |

---

## 2. Páginas del sitio

1. **Inicio** *(Obligatoria)*: Presenta la propuesta de valor principal de "Lienzo Vivo" ("Arte hecho a mano que da vida a tus recuerdos"), muestra destacados de cuadros, servicios y un llamado a la acción directo para cotizar.
2. **Contacto (Contactame)** *(Obligatoria)*: Permite a los clientes enviar solicitudes de encargos personalizados, medidas y consultas de forma directa mediante un formulario.
3. **Nosotros / La Artista**: Cuenta la historia familiar del emprendimiento, la pasión por la pintura al óleo y la conexión emocional detrás de cada obra creada.
4. **Blog**: Espacio para compartir el proceso creativo, reflexiones sobre el arte y el trasfondo de las pinturas de la artista.
5. **Política de Privacidad y Política de Cookies** *(Obligatorias)*: Páginas legales publicadas y enlazadas en el pie de página del sitio.

---

## 3. Planificación y gestión de riesgos

### Plan B (Gestión de Riesgos)

| Riesgo identificado | Qué haremos en cada caso (Acción) | Cuándo se activa |
| :--- | :--- | :--- |
| **1. Fallo o lentitud en el hosting gratuito (InfinityFree)** | Realizar respaldos completos periódicos con All-in-One WP Migration and Backup y restaurar el paquete `.wpress` en un hosting alternativo o entorno local. | Si el sitio presenta errores de servidor (500/503) o tiempo de inactividad superior a 12 horas. |
| **2. Conflicto o error de compatibilidad entre plugins** | Desactivar el plugin conflictivo desde el panel de WordPress (o renombrar su carpeta por FTP) y mantener activos únicamente los plugins esenciales. | Si al instalar o actualizar un plugin la página queda en blanco o se pierden los estilos visuales. |
| **3. Fallo en el envío de correos del formulario de contacto** | Configurar autenticación SMTP o mostrar de forma destacada el correo electrónico directo y redes sociales de Lienzo Vivo en la página Contactame. | Si los mensajes enviados desde Forminator no llegan a la bandeja de entrada. |
```[cite: 1, 3, 4, 5, 6, 11]

---

### 3. Carpeta `proyecto/prompts/` (4 archivos)

#### `proyecto/prompts/00-contexto.md`
```markdown
# Contexto del proyecto — Lienzo Vivo

## Emprendimiento
Lienzo Vivo es un emprendimiento familiar dedicado a la pintura artística hecha a mano en óleo y acrílico (retratos, paisajes, mascotas y cuadros por encargo personalizado).

## Entorno y reglas del examen
- **URL en producción:** https://lienzovivo.infinityfree.me
- **Prototipo de referencia en Stitch:** https://stitch.google.com/projects/4272232486545442662
- **Camino:** Camino 1 (tema oficial de WordPress: Twenty Twenty-Five).
- **Plugins activos:** Yoast SEO, Forminator, All-in-One WP Migration and Backup, Loginizer y W3 Total Cache.
- **Restricciones entregadas a la IA:**
  - No instalar constructores visuales (como Elementor) ni plugins o temas de pago.
  - No usar "Lorem ipsum" ni inventar testimonios, precios o funciones que el sitio no tiene.
  - Priorizar lectura clara en celular, buen contraste, imágenes optimizadas y tiempos de carga rápidos para mantener Lighthouse en verde.
```[cite: 3, 4, 5]

#### `proyecto/prompts/01-home.md`
```markdown
# Prompts — Construcción y ajustes del Home

## Prompt 1: Estructura del Home según prototipo de Stitch
> "Ayúdame a estructurar el home de mi sitio en WordPress usando el tema Twenty Twenty-Five para mi emprendimiento Lienzo Vivo (pinturas hechas a mano en óleo y acrílico), respetando el orden de secciones de mi prototipo en Stitch: sección principal (Hero) con propuesta de valor clara, foto de un cuadro real y botón de acción visible en celular sin hacer scroll; sección Sobre nosotros; sección Nuestros servicios (cuadros por encargo y obras originales); y un llamado final a cotizar enlazado a la página Contactame. Todo con textos reales y buena legibilidad."

### Qué respondió la IA
Propuso dividir la portada en bloques nativos de Twenty Twenty-Five (Columnas, Grupo, Imagen, Encabezados, Párrafos y Botones), evitando plugins externos y recomendando ocultar el título automático de la página "Inicio" para que el Hero quede en la parte superior.

### Qué corregí o rechacé, y por qué
- En la primera versión del Hero dejé el botón "Cotizar ahora" solo al final de la página y aparecía el título "Inicio" arriba; luego corregí eso agregando el llamado a la acción directamente en el Hero para cumplir la prueba de los 5 segundos y la vista móvil sin scroll.
- Ajusté los textos generados para que reflejaran exactamente la historia familiar de Lienzo Vivo (mi madre como pintora y los encargos personalizados), eliminando frases genéricas.
```[cite: 5, 8, 9]

#### `proyecto/prompts/02-imagenes.md`
```markdown
# Prompts — Optimización de imágenes y accesibilidad

## Prompt: Optimización y textos alternativos
> "¿Qué formato, dimensiones máximas y peso debo usar para subir las fotografías de las pinturas de Lienzo Vivo a WordPress en InfinityFree sin que pierdan calidad ni bajen el puntaje de Lighthouse, y cómo redacto el texto alternativo (alt)?"

### Qué respondió la IA
Recomendó exportar las fotografías de los cuadros en formato WebP (o JPEG comprimido liviano), con un ancho máximo acorde a su contenedor web (entre 800 px y 1200 px para bloques de columna), evitar archivos pesados de cámara sin comprimir y añadir atributo `alt` descriptivo en cada imagen desde el editor de WordPress.

### Qué corregí o rechacé, y por qué
- Descarté instalar un plugin adicional de compresión automática de imágenes para no sobrecargar el hosting gratuito InfinityFree; en su lugar, optimicé las imágenes antes de subirlas y mantuve el caché estático configurado.
- Redacté manualmente textos alternativos específicos para cada pintura (describiendo el motivo, técnica y formato) en lugar de usar descripciones genéricas como "imagen cuadro".
```[cite: 1, 2, 5, 9]

#### `proyecto/prompts/03-politicas.md`
```markdown
# Prompts — Políticas de Privacidad y de Cookies

## Prompt: Redacción de páginas legales reales para Lienzo Vivo
> "Redacta el texto para las páginas Política de Privacidad y Política de Cookies en WordPress para mi sitio Lienzo Vivo (https://lienzovivo.infinityfree.me). El sitio usa Twenty Twenty-Five, un formulario de contacto con Forminator que pide nombre, correo electrónico, teléfono y mensaje, y plugins de seguridad y caché (Loginizer y W3 Total Cache), sin publicidad ni analítica de terceros. Debe ser claro, verdadero para mi sitio y fácil de enlazar en el pie de página."

### Qué respondió la IA
Entregó dos textos separados listos para publicar como páginas en WordPress detallando los datos recogidos por Forminator, su finalidad exclusiva de cotización, el acceso restringido, el uso de cookies técnicas/seguridad y cómo borrarlas desde el navegador. También indicó cómo quitar las páginas del menú superior automático y moverlas al menú del pie de página (Footer).

### Qué corregí o rechacé, y por qué
- Al publicar ambas páginas, WordPress las insertó automáticamente en la barra de navegación superior; edité el bloque Navigation de la cabecera para retirarlas de arriba y dejarlas únicamente en el menú del pie de página, eliminando además los enlaces de ejemplo que traía por defecto el tema Twenty Twenty-Five (FAQs, Tienda, Patrones, Temas) y los bloques vacíos sobrantes.
```[cite: 3, 5, 6, 10, 11]

---

### 4. Archivo: `proyecto/examen.md`

*(Guarda tus 4 capturas dentro de una carpeta `proyecto/img/` con los nombres indicados abajo para que se vean directamente en GitHub)*[cite: 5]:

```markdown
# Examen Final — Construyo el home de mi sitio (Lienzo Vivo)

* **Estudiante:** Johana Rojas (Sección 01-D)
* **Emprendimiento:** Lienzo Vivo
* **Camino elegido:** Camino 1 (Tema de WordPress: **Twenty Twenty-Five**)
* **Sitio en producción:** https://lienzovivo.infinityfree.me
* **Prototipo en Stitch:** https://stitch.google.com/projects/4272232486545442662
* **Respaldo `.wpress` en Drive:** https://drive.google.com/file/d/1SDPU9tjMiheyV1PvIOmNkWGqKwqufzrW/view?usp=sharing
* **Fecha de entrega:** 16 de diciembre de 2026

---

## 1. Comparación: Prototipo de Stitch vs. Home publicado

* **Enlace directo al prototipo:** [Ver proyecto en Stitch](https://stitch.google.com/projects/4272232486545442662)

| Prototipo de Stitch (Parcial 02) | Home publicado en producción (`https://lienzovivo.infinityfree.me`) |
| :---: | :---: |
| ![Prototipo Stitch](img/prototipo-stitch.png) | ![Home publicado](img/home-produccion.png) |

---

## 2. Evidencia en Local y en Producción

### Sitio corriendo en entorno Local
![Sitio en Local](img/sitio-local.png)

### Sitio corriendo en Producción (`https://lienzovivo.infinityfree.me`)
![Sitio en Producción](img/sitio-produccion.png)

---

## 3. Resultados de Lighthouse (Móvil — URL de producción)

* **URL medida:** `https://lienzovivo.infinityfree.me`
* **Dispositivo:** Móvil
* **Fecha de medición:** *(completa aquí el día exacto en que tomes la captura, ej. 15/12/2026)*

![Resultado Lighthouse Móvil](img/lighthouse-movil.png)

* **Rendimiento:** *(completa el puntaje obtenido en móvil, ej. 95 / 100)*
* **Accesibilidad:** *(completa el puntaje obtenido en móvil, ej. 100 / 100)*
* **Prácticas recomendadas:** *(completa el puntaje obtenido en móvil, ej. 100 / 100)*
* **SEO:** *(completa el puntaje obtenido en móvil, ej. 92 / 100)*

*(Si alguna categoría quedó bajo 90 puntos, explica aquí en 2 líneas el motivo técnico, por ejemplo latencia puntual del hosting gratuito InfinityFree).*

---

## 4. Reflexión sobre el proyecto

Construir y publicar el sitio de **Lienzo Vivo** me permitió llevar una idea real de emprendimiento familiar desde un prototipo visual en Stitch hasta una web funcional en producción. Lo que más me costó al principio fue adaptar el editor de bloques de **Twenty Twenty-Five**, especialmente al configurar el encabezado y el pie de página para quitar los enlaces de ejemplo del tema y dejar únicamente las secciones reales y las páginas legales de privacidad y cookies. Lo resolví probando los cambios paso a paso en el editor del sitio y revisando cómo se veía cada ajuste en celular y en una ventana de incógnito. Lo que más me gustó construir fue la página de inicio y la presentación de las pinturas hechas a mano, logrando que en pocos segundos se entienda qué ofrecemos y cómo cotizar un cuadro personalizado. La inteligencia artificial me ayudó mucho a estructurar la documentación en Markdown, redactar las políticas ajustadas a mis plugins reales y detectar mejoras de usabilidad en el *hero*; sin embargo, tuve que corregir y filtrar varias sugerencias para no instalar plugins innecesarios ni usar textos genéricos que no representaban nuestro trabajo. Hoy entiendo bien la gestión de páginas, menús, bloques, respaldos con All-in-One WP Migration y optimización básica para Lighthouse, mientras que aspectos más técnicos internos del servidor o del código del tema aún los manejo con apoyo guiado. Si empezara hoy, optimizaría todas las fotografías a WebP desde el inicio antes de subirlas a WordPress. Me gustaría seguir desarrollando este sitio en una etapa 2 incorporando un catálogo más amplio de obras y cotizaciones automatizadas.
```[cite: 1, 2, 3, 4, 5, 6, 9, 10, 11]

---

### Últimos 3 pasos antes de enviar el enlace en AVA
1. **Verifica permisos de tu archivo en Drive** (`[https://drive.google.com/file/d/1SDPU9tjMiheyV1PvIOmNkWGqKwqufzrW/view?usp=sharing](https://drive.google.com/file/d/1SDPU9tjMiheyV1PvIOmNkWGqKwqufzrW/view?usp=sharing)`) para que cualquier persona con el enlace pueda verlo.
2. **Saca las 4 capturas** (`prototipo-stitch.png`, `home-produccion.png`, `sitio-local.png` y `lighthouse-movil.png` en modo móvil sobre `[https://lienzovivo.infinityfree.me](https://lienzovivo.infinityfree.me)`) y guárdalas en `proyecto/img/`[cite: 5].
3. **Sube los archivos en varios commits con mensajes claros** (no uno solo al final) y comprueba que el repositorio esté **público** y sin archivos sensibles (`wp-config.php` o contraseñas)[cite: 5].
