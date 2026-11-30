# Landing de placas solares · dos mejoras

## 1 · Sacar las imágenes del HTML (velocidad)

El bloque de arriba de la landing llevaba **7 imágenes incrustadas en base64**
dentro del propio HTML: 515 KB que el navegador debe descargar y procesar
*antes* de pintar nada. En 4G de móvil eso son ~6,7 s hasta ver algo.

Con las imágenes como archivos:

| | Antes | Después |
|---|---|---|
| Peso del bloque HTML | 572 KB | **57 KB** |
| Las imágenes | bloquean el pintado | cargan en paralelo y se cachean |
| Las de más abajo | se descargaban siempre | `loading="lazy"`, solo al acercarse |

### Pasos

1. En GoHighLevel: **Media / Biblioteca multimedia** → sube los 7 archivos de
   la carpeta `ghl/imagenes/`.
2. Copia la **URL pública** de cada uno.
3. En `ghl/placas-solares-1-arriba-ghl.html`, sustituye cada marcador por su URL:

   | Marcador en el HTML | Archivo a subir |
   |---|---|
   | `URL_LOGO_DLR` | `logo-dlr.webp` |
   | `URL_CASA_BASE` | `casa-base.webp` |
   | `URL_CASA_INSTALADA` | `casa-instalada.webp` |
   | `URL_PLACA_3D` | `placa-3d.webp` |
   | `URL_OBRA_GENERAL` | `obra-chalet-general.webp` |
   | `URL_OBRA_CUBIERTA` | `obra-cubierta-placas.webp` |
   | `URL_OBRA_ANGULO` | `obra-otro-angulo.webp` |

4. Pega el bloque resultante en la landing, en lugar del que hay.

> Si prefieres, pásame las 7 URLs y te devuelvo el archivo ya sustituido.

---

## 2 · API de Conversiones de Meta desde GoHighLevel

### El problema

El píxel solo se dispara si el visitante acepta las cookies de publicidad.
Quien las rechaza o ignora el banner entra en la web, rellena el formulario y
se convierte en cliente, pero **para Meta no ha pasado nada**. Con la campaña
optimizada a `Lead`, Meta se queda sin señales y no aprende a quién enseñar el
anuncio. Se ve en los datos: 24 clics en el enlace y solo 5 visitas contadas.

### La solución

GoHighLevel envía la conversión **desde el servidor**, sin depender de cookies
ni del navegador. Quien rellena el formulario entrega sus datos de forma
explícita, así que la base legal es el propio envío del formulario, no una
cookie de seguimiento.

### Pasos en GoHighLevel

1. **Settings → Integrations → Facebook**: conecta la cuenta y el portfolio
   comercial *Electricidad y Antenas DLR*.
2. Busca **Conversions API** o **Meta Conversions API** (según la versión está
   en *Settings → Integrations* o en *Marketing → Tracking*).
3. Selecciona el conjunto de datos / píxel **1841156110309467**.
4. Mapea el evento: **envío del formulario de la landing solar → `Lead`**.
5. Activa el envío de datos de coincidencia (nombre, teléfono, email). GHL los
   envía **cifrados (hash)**, no en claro.
6. Si GHL pide un **token de acceso**: Administrador de eventos → el píxel →
   Configuración → *API de conversiones* → **Generar token de acceso**.

### Evitar conversiones duplicadas

Al enviar el `Lead` por las dos vías (píxel y servidor), Meta necesita un
`event_id` común para contar una sola conversión. GHL lo gestiona solo cuando
se usa su propia integración. Si acabas montándolo con webhooks a mano, dímelo
y añado el `event_id` al bloque del píxel.

### Cómo comprobar que funciona

Administrador de eventos → el píxel → pestaña **Orígenes de datos**: el evento
`Lead` debe aparecer marcado como recibido por **Servidor** además de por
Navegador. Y en *Calidad de la coincidencia de eventos* subirá la puntuación.
