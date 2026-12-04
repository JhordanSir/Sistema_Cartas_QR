# Sistema de Cartas QR — Sirio Automatiza

Monorepo para digitalizar cartas de restaurantes y publicarlas mediante un QR fijo. El backend es una API NestJS, la interfaz usa Next.js y los datos se almacenan en PostgreSQL mediante Prisma.

Las **Fases 0 a 7 están implementadas**: fundamentos, autenticación, backoffice, ciclo de vida de restaurantes, perfil del dueño, digitalización con Gemini, gestión completa de la carta, QR fijo persistido y analítica de vistas, con pruebas e imágenes Docker compatibles con Dokploy.

## Estructura

```text
backend/               API NestJS (@sirio/api): autenticación, restaurantes y healthchecks
  prisma/
    migrations/        migraciones versionadas
    schema.prisma      modelo multi-tenant
  prisma.config.ts     configuración de Prisma (lee el .env de la raíz)
  Dockerfile           imagen de producción de la API
frontend/              Next.js App Router (@sirio/web): carta pública, panel del dueño y backoffice
  Dockerfile           imagen de producción de la web
shared/                utilidades y tipos compartidos (@sirio/shared)
docker/                gateway Nginx (nginx.conf y su Dockerfile)
tests/                 E2E y capturas de referencia con Playwright
rabbitmq/              tutorial productor/consumidor de RabbitMQ en Python (aparte de la app)
compose.yml            despliegue de producción/Dokploy con gateway Nginx interno
compose.dev.yml        puertos loopback solo para desarrollo local
compose.nginx-host.yml publicación opcional del gateway para un Nginx externo
```

## Requisitos

- Node.js 24 o superior.
- pnpm 11.1.1.
- Docker Engine y Docker Compose.

## Inicio rápido con Docker

1. Crea el archivo local de configuración en la raíz:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Reemplaza en `.env` las contraseñas y secretos de ejemplo. Usa valores URL-safe para `POSTGRES_PASSWORD`.

3. Instala y levanta el stack:

   ```powershell
   pnpm install --frozen-lockfile
   pnpm compose:dev
   ```

4. Comprueba:

   - Web: `http://127.0.0.1:3000`
   - Health de web: `http://127.0.0.1:3000/health`
   - Health de API mediante el proxy: `http://127.0.0.1:3000/api/health`
   - Login del backoffice: `http://127.0.0.1:3000/login`
   - Login del dueño: `http://127.0.0.1:3000/admin/login`

`compose.yml` ejecuta las migraciones y el seed idempotente del administrador inicial antes de iniciar la API; después espera los healthchecks de PostgreSQL, API y web. `compose.dev.yml` publica los puertos necesarios únicamente en loopback. Para detener los contenedores sin borrar datos:

```powershell
pnpm compose:dev:down
```

No uses `docker compose down --volumes` si quieres conservar la base y las imágenes.

## Desarrollo nativo

Expón PostgreSQL y API únicamente en loopback usando el override local:

```powershell
docker compose --env-file .env -f compose.yml -f compose.dev.yml up -d postgres
pnpm db:deploy
pnpm dev
```

Las apps leen el mismo `.env` de la raíz; no se requieren archivos `.env` dentro de `backend` ni `frontend`.

## Validaciones

```powershell
pnpm db:validate
pnpm lint
pnpm check:dead-code
pnpm typecheck
pnpm test
pnpm build
pnpm exec playwright install chromium webkit
pnpm test:e2e
pnpm test:visual
pnpm test:paralelo
```

La suite E2E presupone que el Compose está levantado y corre en tres perfiles: Chromium de escritorio, Chrome móvil (Pixel 7) y Safari móvil (iPhone 14). WebKit se instala aparte, de ahí el `webkit` en el comando de instalación.

`pnpm test:visual` no hace aserciones: recorre las doce pantallas a 390, 768 y 1280 px y escribe PNG en `artifacts/capturas/<VISUAL_LABEL>/` para revisión de diseño.

### Pruebas en paralelo

`pnpm test:paralelo` ejecuta [`tests/paralelo/`](tests/paralelo/), 17 pruebas de solo lectura (portada, accesos, carta inexistente y health check) con su propia configuración, [`playwright.paralelo.config.ts`](playwright.paralelo.config.ts). Sirven para ver cómo Playwright reparte el trabajo entre workers, así que la configuración no fija nada y todo se elige al ejecutar:

```powershell
pnpm test:paralelo --workers=1                    # en serie
pnpm test:paralelo --workers=4 --fully-parallel   # 4 workers, reparto por prueba
pnpm test:paralelo --fully-parallel --shard=1/2 "--reporter=blob,line"
```

Sin `--workers`, Playwright usa la mitad de los núcleos lógicos. Cada corrida deja, además del reporte HTML en `artifacts/paralelo/html/`, una línea de tiempo con una fila por worker y una barra por prueba en `artifacts/paralelo/<corrida>/timeline.html`. Necesitan el Compose levantado. La suite funcional (`pnpm test:e2e`) sigue en serie.

El informe [docs/pruebas-paralelas.md](docs/pruebas-paralelas.md) (también en [Word](docs/pruebas-paralelas.docx)) explica cómo funciona la ejecución paralela en Playwright y muestra las mediciones, las líneas de tiempo y los reportes de este ejemplo.

`pnpm peers check` permite confirmar que las versiones fijadas no tienen peer dependencies incompatibles.

## Variables de entorno

El contrato completo está en [`.env.example`](.env.example). Las dos URLs de base resuelven contextos distintos:

- `DATABASE_URL`: comandos Prisma ejecutados desde el host (`localhost`).
- `DATABASE_URL_DOCKER`: API dentro de Compose (`postgres-internal`).

`API_INTERNAL_URL` se usa únicamente en desarrollo nativo. En Compose, la web usa automáticamente el alias privado `api-internal`, evitando colisiones con servicios de otros proyectos Dokploy. Ningún secreto se copia dentro de las imágenes Docker.

`PUBLIC_APP_URL` debe ser el origen HTTPS canónico y definitivo de producción, por ejemplo `https://cartas.example.com`, sin una ruta adicional. Configúralo antes de crear el primer restaurante: cada alta materializa y guarda el QR con `PUBLIC_APP_URL/{slug}`. Cambiar esa variable después no altera los QR ya impresos ni sus archivos persistidos.

Los secretos JWT de access y refresh deben ser distintos y tener al menos 32 caracteres. `JWT_ISSUER` y `JWT_AUDIENCE` se validan al verificar cada token. El administrador inicial se crea una sola vez desde `INITIAL_ADMIN_EMAIL` e `INITIAL_ADMIN_PASSWORD`.

Toda contraseña que se fija —`INITIAL_ADMIN_PASSWORD`, la inicial de un restaurante, un cambio o un reseteo— debe tener entre 8 y 128 caracteres con al menos una mayúscula, una minúscula y un número. La API valida `INITIAL_ADMIN_PASSWORD` al arrancar y no inicia si no cumple. Un login nunca vuelve a aplicar la regla: las contraseñas emitidas antes siguen funcionando, y los formularios de acceso solo recomiendan una más fuerte sin impedir la entrada.

## Autenticación

El login requiere indicar explícitamente el rol para evitar ambigüedades entre cuentas de dueño y administrador:

```json
{
  "email": "admin@example.com",
  "password": "contraseña-segura",
  "role": "ADMIN"
}
```

Endpoints disponibles bajo `/api/auth`:

- `POST /login`: entrega access y refresh token.
- `POST /refresh`: rota el refresh token; reutilizar el anterior revoca la sesión.
- `POST /logout`: revoca la sesión asociada.
- `GET /me`: devuelve el principal autenticado.
- `POST /password`: cambio propio del dueño.
- `POST /admin/password`: cambio propio del administrador inicial.
- `POST /admin/owners/:ownerId/reset-password`: reseteo de un dueño, exclusivo del administrador.

Las contraseñas usan Argon2id. Cambiar o resetear una contraseña revoca todas las sesiones de esa cuenta. Todas las rutas son privadas por defecto; solo healthchecks, autenticación y consulta de un restaurante público están marcadas explícitamente como públicas.

La web conserva access y refresh tokens en cookies `HttpOnly`, `SameSite=Strict`; el navegador no expone los JWT a JavaScript. Los Route Handlers de Next.js actúan como BFF, validan el origen de las mutaciones y renuevan la sesión cuando corresponde.

El informe [docs/autenticacion-jwt.md](docs/autenticacion-jwt.md) (también en [Word](docs/autenticacion-jwt.docx)) explica cómo se firman y verifican los tokens, y muestra la evidencia de cada caso contra el sistema real: login, bearer token (`200`, `401` y `403`), el contenido del token, la rotación con detección de reutilización, el logout y las cookies del navegador.

## Backoffice y restaurantes

El administrador ingresa por `/login` y gestiona los restaurantes en `/backoffice`. El alta solicita nombre, correo del dueño y contraseña inicial; crea transaccionalmente la cuenta, la relación, un slug único e inmutable y el QR permanente (payload público, PNG y SVG).

Endpoints de administración bajo `/api/backoffice/restaurants`:

- `GET /`: listado, búsqueda y filtro por estado.
- `POST /`: alta de restaurante y dueño.
- `PATCH /:id/status`: deshabilitar o reactivar sin bloquear el panel del dueño.
- `DELETE /:id`: eliminación definitiva; exige `acknowledgePermanentDeletion: true` y el texto exacto `ELIMINAR <slug>` o `DELETE <slug>` (el backoffice pide el del idioma de la interfaz).

`GET /api/restaurants/public/:slug` devuelve solo restaurantes habilitados con sus categorías y productos disponibles, junto con los datos de contacto que el dueño haya cargado: `contactPhone`, `whatsapp`, `address`, `instagramUrl`, `facebookUrl`, `tiktokUrl` y `hasLogo`. `GET /api/restaurants/public/:slug/logo` sirve el logo con la misma regla: un restaurante deshabilitado deja de exponerlo en el mismo instante en que su carta responde 404. La ruta web `/{slug}` muestra la carta publicada y responde con la página 404 cuando el local está deshabilitado o eliminado.

La eliminación usa cascadas de PostgreSQL, elimina al dueño si ya no administra otro restaurante y registra primero una tarea durable de limpieza del directorio `restaurants/<uuid>`. Si el volumen falla, la API conserva la tarea y la reintenta al arrancar, evitando archivos sin seguimiento.

## Panel del dueño y perfil

El dueño ingresa por `/admin/login` y administra su perfil en `/admin`. La sesión usa el mismo BFF seguro del backoffice, pero conserva y valida explícitamente el rol `OWNER` para impedir cruces entre paneles.

Endpoints del propietario:

- `GET /api/owner/restaurants`: restaurantes asociados a la cuenta autenticada.
- `GET /api/owner/restaurants/:restaurantId/profile`: perfil, protegido por rol y pertenencia.
- `PATCH /api/owner/restaurants/:restaurantId/profile`: actualización multipart de teléfono, WhatsApp, dirección, ciudad, redes y logo.
- `GET /api/owner/restaurants/:restaurantId/logo`: lectura autenticada del logo.

El logo admite PNG, JPG o WebP con un máximo de 2 MB. La API comprueba tanto el MIME declarado como la firma binaria y guarda el archivo en `restaurants/<uuid>/profile/logo`. Las redes sociales son opcionales, requieren HTTPS y se restringen al dominio de la plataforma indicada.

### Clima de la zona (Open-Meteo)

La tarjeta «Clima ahora» del perfil es una de las dos partes del frontend que llaman a un tercero sin pasar por el BFF; la otra es la vista de países, más abajo. El navegador consulta directamente la [Geocoding API](https://open-meteo.com/en/docs/geocoding-api) y la [Forecast API](https://open-meteo.com/en/docs) de Open-Meteo, que son públicas, no piden clave y aceptan CORS. La lógica vive en [`frontend/src/lib/weather.ts`](frontend/src/lib/weather.ts).

- La consulta usa el campo **Ciudad** del perfil, no la dirección: la geocodificación solo entiende nombres de lugar o códigos postales, no calles. La búsqueda se limita a Perú.
- La tarjeta muestra la región que encontró Open-Meteo junto a la ciudad guardada. Algunos distritos de Lima (Barranco, San Miguel) no existen en su base y se resuelven a pueblos homónimos de otras regiones; la región deja ver el error.
- Se consulta al abrir el perfil y al guardar otra ciudad. En inglés la temperatura se pide en °F.
- La licencia CC BY 4.0 exige el enlace «Weather data by Open-Meteo.com» junto a los datos.
- **El plan gratuito es solo para uso no comercial** (menos de 10 000 llamadas al día). Antes de cobrar a los restaurantes hay que contratar una clave comercial de Open-Meteo.

La carta pública muestra la ciudad a continuación de la dirección.

### Países e idiomas (countries.dev)

La tarjeta «Países del mundo» del perfil lleva a `/admin/countries`, un ejemplo de llamadas asíncronas con `fetch` y `async/await` desde el navegador. Al elegir una región se recarga la lista de países. Al elegir un país aparece una tabla con sus idiomas, cada uno con su nombre en esa lengua, bajo el nombre nativo del país, su bandera y su capital. La lógica vive en [`frontend/src/lib/countries.ts`](frontend/src/lib/countries.ts).

- La fuente es [countries.dev](https://countries.dev), antes apicountries.com: pública, sin clave y con CORS. restcountries.com v3.1 ya no responde, y su v5 exige cuenta y clave.
- Son tres llamadas encadenadas: `GET /regions`, `GET /region/{región}` y `GET /alpha/{código}`. Una elección nueva cancela con `AbortController` la llamada que reemplaza, y una llamada que falla ofrece «Reintentar».
- Se ocultan Antarctic, Antarctic Ocean y Polar, que tienen un solo territorio cada una.
- Los países y los idiomas se nombran en el idioma del panel con `Intl.DisplayNames`. Los continentes salen de los mensajes, porque Chrome no trae nombres para sus códigos M.49.
- La última región y el último país se recuerdan en `localStorage`, solo en ese dispositivo.

El informe [docs/llamadas-asincronas.md](docs/llamadas-asincronas.md) (también en [Word](docs/llamadas-asincronas.docx)) explica las promesas, `async/await`, `fetch` y su cancelación, y cómo funciona este ejemplo, con capturas de la vista y de DevTools.

## Digitalización con Gemini

El dueño digitaliza su carta desde `/admin/menu`. Puede enviar de 1 a 5 fotografías JPG, PNG o WebP, con un máximo de 3 MB por archivo y 12 MB totales. La API valida también la firma binaria antes de enviar las imágenes inline a Gemini. Las fotos se procesan en memoria y no se almacenan en Sirio.

Gemini devuelve un objeto estructurado con categorías, productos, descripciones, precios, variantes, adicionales y una estimación de colores/tipografía. El núcleo valida y normaliza ese objeto; luego reemplaza la carta y el estilo en una sola transacción de PostgreSQL. Si algo falla, la carta anterior permanece intacta. El panel permite corregir o completar cualquier producto y refleja el cambio inmediatamente en `/{slug}`.

Endpoints del propietario:

- `GET /api/owner/restaurants/:restaurantId/menu`: carta publicada.
- `POST /api/owner/restaurants/:restaurantId/menu/digitize`: carga multipart bajo el campo `photos` y publicación síncrona.
- `PATCH /api/owner/restaurants/:restaurantId/menu/products/:productId`: edición posterior de un producto.

`GEMINI_TIMEOUT_MS` controla el timeout por intento y `GEMINI_MAX_RETRIES` limita los reintentos. Solo se reintentan fallos transitorios (408, 429, 5xx, timeout o red), con backoff exponencial y jitter. Tras fallos repetidos se abre temporalmente el circuito para proteger la API y entregar un mensaje claro al dueño.

### Canal en tiempo real (WebSocket)

La API expone un WebSocket en `/api/realtime` (`@nestjs/platform-ws`, protocolo `ws` puro). El navegador lo abre sobre el origen de la web y Next.js reenvía el upgrade a Nest mediante un `rewrite`, igual que `/api/auth/*`; en Compose, Nginx conserva las cabeceras `Upgrade` y `Connection`.

- **Handshake:** exige un `Origin` permitido (`CORS_ORIGINS`, `PUBLIC_APP_URL` o el host que el navegador visitó), la cookie `sirio_access` y una sesión activa de rol `OWNER`. Si falla, el socket se cierra con `4403` (origen) o `4401` (sesión).
- **Suscripción:** `{ "event": "subscribe", "data": { "topic": "digitization", "restaurantId": "<uuid>", "progressId": "<uuid>" } }`. La API comprueba que el restaurante pertenezca al dueño y responde `subscribed` o `error` con `ACCESS_DENIED`, `INVALID_MESSAGE`, `SESSION_EXPIRED` o `TOO_MANY_SUBSCRIPTIONS` (máximo 4 por conexión).
- **Vida de la conexión:** ping cada 20 s, cierre del socket que no contesta y cierre con `4408` a los 5 minutos. Los mensajes del cliente no pueden superar 4 KB.

Las suscripciones viven en memoria del proceso de la API, que en Compose es una sola réplica.

**Progreso de la digitalización.** Al pulsar «Digitalizar», `/admin/menu` genera un `progressId`, abre el socket, se suscribe y solo entonces envía las fotos con la cabecera `x-digitization-progress-id`, que el BFF reenvía a Nest. `DigitizeMenu` publica cada etapa real como `{ "event": "digitization.progress", "data": { "progressId", "stage", … } }`:

| `stage` | Cuándo | Datos extra |
|---|---|---|
| `received` | Fotos validadas y restaurante del dueño | `photoCount` |
| `reading` | Empieza un intento contra Gemini | `attempt`, `maximumAttempts` |
| `retrying` | Ese intento falló y se reintenta | `attempt`, `maximumAttempts` |
| `validating` | Gemini respondió; se valida la carta | — |
| `saving` | Se guarda el borrador en PostgreSQL | — |
| `completed` | Borrador guardado | `categoryCount`, `productCount` |
| `failed` | Falló tras recibir las fotos | `code` (el mismo de la respuesta HTTP) |

La respuesta HTTP sigue decidiendo el resultado. Si el socket no conecta (por ejemplo, sesión caducada que no se pudo renovar), la pantalla muestra una sola línea genérica y nunca etapas inventadas.

El informe [docs/websocket.md](docs/websocket.md) (también en [Word](docs/websocket.docx)) explica dónde se agregó cada pieza y reúne las capturas y los frames de una digitalización real como evidencia.

## Gestión de la carta

Desde `/admin/menu`, el dueño puede crear, renombrar, reordenar y eliminar secciones; también puede crear, mover, editar y eliminar productos. Cada sección elige además cómo se presenta en la carta pública: `LIST` (filas compactas, el valor por defecto) o `CARDS` (una tarjeta por plato, con la foto como protagonista). El estilo viaja en el borrador y en el snapshot publicado, así que cambiarlo marca la carta como pendiente de publicar y no llega al comensal hasta confirmarlo. Cada producto admite precio base, descripción, variantes y adicionales con precios propios, además de una imagen opcional PNG, JPG o WebP de hasta 4 MB validada por firma binaria.

La disponibilidad es independiente de la eliminación: marcar un producto como no disponible conserva todos sus datos en el panel y lo retira inmediatamente de la carta pública. Al volver a habilitarlo reaparece en la misma URL `/{slug}`; ninguna edición cambia el enlace que usará el QR.

Endpoints de gestión bajo `/api/owner/restaurants/:restaurantId/menu`:

- `POST /categories`, `PATCH|DELETE /categories/:categoryId` y `PUT /categories-order`. El alta y la edición aceptan `layout` opcional (`LIST` o `CARDS`); omitirlo conserva el estilo actual.
- `POST /products`, `PATCH|DELETE /products/:productId` y `PATCH /products/:productId/availability`.
- `PUT /categories/:categoryId/products-order`.
- `PUT|GET|DELETE /products/:productId/image`.
- `GET /products/stream?delayMs=0..1000`: todos los productos del borrador como NDJSON (`application/x-ndjson`), un objeto por línea, leídos de PostgreSQL por lotes mientras el cliente los consume. `delayMs` agrega una pausa entre objetos para poder verlos llegar; si el cliente se desconecta, la API deja de leer. La página `/admin/stream`, enlazada desde Carta, los muestra a medida que llegan.

El informe [docs/stream-objetos.md](docs/stream-objetos.md) (también en [Word](docs/stream-objetos.docx)) explica cómo se hace un stream de objetos en Node.js y cómo funciona este ejemplo, con capturas del navegador, de DevTools, de curl y del registro de la API.

La imagen pública se sirve únicamente si el restaurante y el producto están habilitados. Las eliminaciones de producto o sección retiran también sus archivos del volumen persistente.

### CSV del restaurante

Desde Carta, «Abrir un CSV» lleva a `/admin/csv`. Un Web Worker lee el archivo por partes (RFC 4180, con comillas y saltos de línea dentro de los campos), detecta el separador (coma, punto y coma o tabulador) y la codificación (UTF-8 o Windows-1252, la del CSV de Excel en español), marca las filas con otra cantidad de columnas y se queda con los datos: la página solo le pide la página que muestra, y el orden y la búsqueda también ocurren en el worker. El dueño puede guardar el CSV con **Guardar** (se conserva solo el último, hasta 20 MB) y la página lo vuelve a abrir al entrar.

- `GET /api/owner/restaurants/:restaurantId/csv`: nombre, tamaño y fecha del CSV guardado; `404` si todavía no hay.
- `PUT /api/owner/restaurants/:restaurantId/csv`: multipart con el campo `file`. Acepta `.csv`, `.tsv` o `.txt` de texto (sin bytes NUL) y reemplaza el anterior.
- `GET /api/owner/restaurants/:restaurantId/csv/content`: el archivo tal como se guardó, enviado por partes para que el worker lo procese mientras llega.

El informe [docs/csv-web-workers.md](docs/csv-web-workers.md) (también en [Word](docs/csv-web-workers.docx)) explica qué es un Web Worker y cómo funciona este ejemplo, con capturas de la página y de DevTools y mediciones con archivos de 1, 5 y 20 MB.

## Código QR y carta pública

El dueño administra su código desde `/admin/qr`. Allí puede previsualizarlo, copiar el enlace permanente y descargarlo en los dos formatos disponibles: PNG para uso digital o impresión rápida y SVG para imprenta o gran formato. El enlace contenido por el QR es exactamente `PUBLIC_APP_URL/{slug}`.

Al crear el restaurante se almacenan una única vez el payload y los bytes PNG/SVG. El slug, la URL y ambos archivos quedan protegidos contra modificaciones: editar el menú, precios, disponibilidad o nombre visible cambia lo que ve el cliente, nunca el código que ya se imprimió. Se considera legado un restaurante que aún tiene los tres campos `qrPayload`, `qrPng` y `qrSvg` sin materializar; al consultar por primera vez el QR, su dueño los completa una sola vez con el `PUBLIC_APP_URL` vigente. Por ello, una base existente también debe configurar el dominio final antes de abrir `/admin/qr` para sus restaurantes antiguos.

La web expone rutas BFF de Next.js bajo `/api/owner/...`; estas reenvían al endpoint homónimo de Nest sin exponer JWT al navegador. Todas están restringidas al dueño asociado al restaurante:

- `GET /api/owner/restaurants/:restaurantId/qr`: devuelve la identidad y URL pública fija.
- `GET /api/owner/restaurants/:restaurantId/qr/png` y `.../svg`: muestran el documento QR.
- `GET /api/owner/restaurants/:restaurantId/qr/png?download=true` y `.../svg?download=true`: entregan el archivo como descarga con un nombre basado en el slug.

La carta pública muestra el logo, la dirección, el teléfono, el WhatsApp y las redes que el dueño haya completado en su perfil; los campos vacíos simplemente no se pintan. Cuando hay WhatsApp se ofrece además un botón flotante siempre accesible. Cada carta declara sus propios metadatos (`generateMetadata`), así que compartir el enlace muestra el nombre del restaurante en lugar del título genérico de Sirio.

La carta pública está en `/{slug}`, no requiere inicio de sesión y se sirve solo mientras el restaurante esté habilitado. Muestra únicamente productos disponibles y omite del índice y de la carta las categorías que quedan sin productos visibles; en móvil ofrece un índice horizontal de las categorías restantes que lleva a cada sección sin ocultar la navegación principal. Si el restaurante se deshabilita, el QR conserva su identidad, pero la URL pública responde 404 hasta reactivarlo.

## Persistencia

- `postgres_data`: datos de PostgreSQL.
- `uploads_data`: logos e imágenes de productos bajo `/app/storage`; las fotos fuente de la carta no se conservan.

Los payloads y documentos QR se guardan en PostgreSQL junto al restaurante, no en `uploads_data`.

Ambos son volúmenes Docker nombrados y sobreviven a recreaciones de contenedores.

## Productor y consumidor con RabbitMQ

[`rabbitmq/`](rabbitmq/) recrea el tutorial oficial «Hello World!» de RabbitMQ en Python: `send.py` publica un mensaje en la cola `hello` y `receive.py` lo consume. RabbitMQ corre en la imagen oficial de Docker (`rabbitmq:4.4-management`). Es un ejemplo aparte: la aplicación de cartas no usa RabbitMQ. Los pasos están en [`rabbitmq/README.md`](rabbitmq/README.md).

El informe [docs/rabbitmq-productor-consumidor.md](docs/rabbitmq-productor-consumidor.md) (también en [Word](docs/rabbitmq-productor-consumidor.docx)) explica los conceptos y el código, y muestra dos pruebas con capturas de las terminales y de la interfaz de gestión. En la primera, el consumidor recibe cada mensaje en cuanto se envía. En la segunda, la cola guarda tres mensajes hasta que se conecta el consumidor.

## Checklist académico

[`docs/informe-final.md`](docs/informe-final.md) (también en [Word](docs/informe-final.docx)) es el informe del proyecto final. Presenta la arquitectura en n capas con cuatro tecnologías en funcionamiento: servicios REST, Web Workers, llamadas asíncronas y JWT. Para REST incluye un ciclo CRUD real con `curl` contra la API, con sus códigos de error, y resume además lo que se entregó en el parcial.

[`docs/informe.md`](docs/informe.md) es el informe del parcial: explica con diagramas, fragmentos de código y capturas cómo se implementaron la arquitectura en n capas, los componentes con y sin estado, la internacionalización y la validación con expresiones regulares. [`docs/checklist-academico.md`](docs/checklist-academico.md) muestra, con archivo y línea, cómo cumple el proyecto cada requisito del checklist: arquitectura en n capas, componentes con y sin estado, menú desplegable de idioma y validación del formulario de acceso con expresiones regulares.

## Despliegue con Dokploy

Consulta la guía paso a paso en [`docs/dokploy.md`](docs/dokploy.md). En resumen: crea un servicio **Docker Compose**, usa `./compose.yml`, carga las variables de producción en la pestaña Environment y asigna el dominio nativo al servicio `nginx` en el puerto interno `80`. Define `PUBLIC_APP_URL` con ese dominio HTTPS final antes de crear restaurantes para que los QR impresos apunten al origen correcto.
