# Informe final — Sistema de Cartas QR

|  |  |
|---|---|
| **Universidad** | [Completar] |
| **Facultad / Escuela** | [Completar] |
| **Curso** | [Completar] |
| **Docente** | [Completar] |
| **Integrantes** | [Completar] |
| **Fecha de entrega** | [Completar] |

---

## Índice

1. [Introducción](#1-introducción)
2. [Arquitectura en n capas](#2-arquitectura-en-n-capas)
3. [Servicios REST](#3-servicios-rest)
4. [Web Workers](#4-web-workers)
5. [Llamadas asíncronas](#5-llamadas-asíncronas)
6. [Autenticación con JWT](#6-autenticación-con-jwt)
7. [Tecnologías del parcial](#7-tecnologías-del-parcial)
8. [Pruebas](#8-pruebas)
9. [Despliegue](#9-despliegue)
10. [Conclusiones](#10-conclusiones)
11. [Anexos](#11-anexos)

---

## 1. Introducción

**Sistema de Cartas QR** digitaliza la carta física de un restaurante y la publica bajo un código QR que nunca cambia. El dueño fotografía su carta, Gemini la convierte en secciones y productos, el dueño la corrige y la publica. El comensal escanea el QR con su celular y ve la carta vigente.

| Audiencia | Superficie | Qué hace |
|---|---|---|
| Comensal | Carta pública `/{slug}` | Consulta platos, precios y datos de contacto |
| Dueño del restaurante | Panel `/admin` | Edita su perfil y su carta, descarga el QR, revisa estadísticas, abre su CSV de ventas y consulta países |
| Administrador de la plataforma | Backoffice `/backoffice` | Da de alta, pausa y elimina restaurantes |

| Parte | Tecnología |
|---|---|
| Interfaz y servidor web | Next.js 16.3 (App Router), React 19.2 y Tailwind CSS 4 |
| API de negocio | NestJS 11.2 con TypeScript |
| Base de datos | PostgreSQL 17 con Prisma 7.10 |
| Autenticación | JWT (`@nestjs/jwt`) y contraseñas con Argon2id |
| Código compartido | Paquete `@sirio/shared` dentro del monorepo pnpm |
| Pruebas | Jest y Testing Library (unitarias), Playwright (extremo a extremo) |
| Despliegue | Docker Compose con Nginx, publicado en Dokploy |

El enunciado pide presentar el proyecto final sobre una arquitectura en n capas, con cuatro tecnologías en funcionamiento además de las del parcial. Esta tabla indica dónde está cada una:

| Requisito | Dónde funciona en el sistema | Sección |
|---|---|---|
| Arquitectura en n capas | Navegador → BFF Next.js → API NestJS → PostgreSQL, y cuatro subcapas dentro de cada módulo de la API | 2 |
| Servicios REST | 45 rutas de la API en `/api`, cada una con su ruta espejo en el BFF | 3 |
| Web Workers | El visor de CSV de `/admin/csv` lee y consulta el archivo en un worker dedicado | 4 |
| Llamadas asíncronas | `/admin/countries` encadena tres llamadas con `fetch`, `async/await` y `AbortController` | 5 |
| JWT | *Access* y *refresh token* firmados, guards globales y sesiones revocables | 6 |
| Tecnologías del parcial | Componentes con y sin estado, i18n, expresiones regulares, servicio externo y WebSocket | 7 |

Todas las capturas son de la aplicación real corriendo en Docker Compose. Las de terminal se dibujaron a partir de la transcripción exacta de los comandos ejecutados, con las contraseñas y los tokens ocultos.

---

## 2. Arquitectura en n capas

Una arquitectura en n capas divide el sistema en niveles con una sola responsabilidad. Cada capa conoce solo a la siguiente y le habla a través de una interfaz definida. En este proyecto la división aparece dos veces: en el sistema completo, con cuatro capas que corren como procesos distintos, y dentro de cada módulo de la API, con cuatro subcapas.

### 2.1 Las cuatro capas del sistema

La figura 1 muestra las capas y, con una etiqueta de color, dónde funciona cada tecnología que pide el enunciado.

![Capas del sistema con las tecnologías pedidas](img/informe-final/00-capas-tecnologias.png)

*Figura 1. Las cuatro capas. REST une el BFF con la API; los Web Workers y las llamadas asíncronas viven en el navegador; JWT atraviesa todas las capas.*

1. **Presentación (navegador).** Los componentes de React dibujan las pantallas y reciben lo que la persona escribe. No conocen la base de datos ni pueden leer los tokens de sesión.
2. **BFF (*Backend for Frontend*).** Next.js genera las páginas en el servidor y, con sus *Route Handlers*, hace de intermediario entre el navegador y la API. Guarda los JWT en cookies `HttpOnly` y los convierte en la cabecera `Authorization: Bearer` de cada petición a la API.
3. **Negocio (API NestJS).** Expone los servicios REST y aplica las reglas del dominio: quién puede editar qué restaurante, cómo se valida un precio, cuándo se publica una carta.
4. **Datos.** PostgreSQL guarda cuentas, sesiones, restaurantes, cartas y estadísticas. Un volumen guarda logos, fotos de productos y el CSV de cada restaurante.

La regla que más pesa es de seguridad: **el navegador nunca habla con la API ni con la base de datos**.

```
navegador → Next.js (BFF) → api-internal:3001 (NestJS) → postgres-internal:5432
```

En Docker Compose la API y PostgreSQL ni siquiera publican puertos hacia fuera: solo Nginx recibe tráfico, y lo entrega a Next.js. Las dos únicas salidas directas del navegador son countries.dev y Open-Meteo, dos servicios públicos sin clave que el enunciado pedía consumir desde el frontend.

### 2.2 Las capas dentro de la API

Cada módulo de la API (`auth`, `restaurants`, `digitization`, `menu-management`, `csv-files`, `analytics`) repite la misma partición, al estilo de la **arquitectura hexagonal**, o de puertos y adaptadores:

| Subcapa | Responsabilidad | Depende de |
|---|---|---|
| `domain` | Tipos, errores y reglas de negocio | Nada: no importa NestJS ni Prisma |
| `application` | Casos de uso y **puertos**, las interfaces de lo que necesitan | Solo de `domain` |
| `infrastructure` | **Adaptadores** concretos: Prisma, sistema de archivos, Gemini, generador de QR, firma de JWT | Implementa los puertos |
| `presentation` | Controladores REST, DTOs con `class-validator`, guards y traducción de errores a códigos HTTP | Llama a los casos de uso |

Las dependencias apuntan hacia el dominio. Un caso de uso no sabe que existe Prisma: recibe por su constructor un objeto que cumple el puerto.

```ts
// menu-management/application/use-cases/product.use-cases.ts — el caso de uso
export class UpdateProduct {
  constructor(private readonly repository: ProductManagementRepository) {}   // un puerto, no Prisma
}

// menu-management/menu-management.module.ts — el único lugar que conoce el adaptador
{
  inject: [PRODUCT_REPOSITORY],
  provide: UPDATE_PRODUCT,
  useFactory: (repository: ProductManagementRepository) => new UpdateProduct(repository),
},
```

Por eso un caso de uso se prueba con un repositorio simulado, sin base de datos ni servidor, y cambiar el almacenamiento local por uno en la nube solo exige un adaptador nuevo que cumpla el mismo puerto.

### 2.3 Diagrama de componentes

El diagrama de componentes baja un nivel: dibuja cada módulo de la API como una pieza propia y muestra con qué se conecta. Se generó con [Archify](https://github.com/tt-a1i/archify) y su versión interactiva está en [`docs/diagrams/component-diagram.html`](diagrams/component-diagram.html).

<!-- docx: landscape -->
![Diagrama de componentes generado con Archify](img/informe/06-diagrama-componentes.png)

*Figura 2. Diagrama de componentes: un componente por módulo de la API, la frontera del BFF y los dos servicios externos.*

---

## 3. Servicios REST

### 3.1 Cómo se aplica REST

REST (*Representational State Transfer*) organiza una API alrededor de **recursos** con una URL propia, sobre los que se opera con los **verbos** de HTTP. La API del proyecto sigue esas convenciones:

| Principio | Cómo se cumple |
|---|---|
| Recursos con URL | `/owner/restaurants/{id}/menu/products/{productId}` identifica un producto de un restaurante |
| Verbos con significado | `GET` lee, `POST` crea, `PATCH` modifica en parte, `PUT` reemplaza (orden, imagen, CSV), `DELETE` elimina |
| Códigos de estado | `200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `413` según el resultado (sección 3.4) |
| Sin estado en el servidor | Cada petición trae su JWT en `Authorization`; la API no guarda sesión en memoria |
| Representación JSON | Peticiones y respuestas en `application/json`; los errores con forma fija `{ message, error, statusCode, code }` |
| Jerarquía por audiencia | `/auth`, `/owner/...` (dueño), `/backoffice/...` (administrador) y `/restaurants/public/...` (sin sesión) |

### 3.2 Catálogo de recursos

La API publica 45 rutas bajo el prefijo `/api`. Esta tabla las agrupa por módulo:

| Módulo | Rutas principales | Quién |
|---|---|---|
| `auth` | `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, `GET /auth/me`, `POST /auth/password`, `POST /auth/admin/password`, `POST /auth/admin/owners/{id}/reset-password` | Público, dueño o administrador |
| `restaurants` | `GET /owner/restaurants`; `GET` y `PATCH .../{id}/profile`; `GET .../{id}/logo`, `.../qr`, `.../qr/{format}` | Dueño |
| `restaurants` | `GET` y `POST /backoffice/restaurants`; `PATCH .../{id}/status`; `DELETE .../{id}` | Administrador |
| `restaurants` | `GET /restaurants/public/{slug}`, `GET .../{slug}/logo` | Público |
| `menu-management` | `POST`, `PATCH`, `DELETE` de `.../menu/categories`; `POST`, `PATCH`, `DELETE` de `.../menu/products`; `PATCH .../availability`; `PUT` de orden e imagen | Dueño |
| `menu-management` | `GET .../menu/products/stream` (NDJSON, objetos uno a uno) | Dueño |
| `digitization` | `GET .../menu`, `POST .../menu/digitize`, `POST .../menu/publish`, `POST .../menu/template` | Dueño |
| `csv-files` | `GET`, `PUT .../csv` y `GET .../csv/content` | Dueño |
| `analytics` | `POST /restaurants/public/{slug}/view`; `GET` de estadísticas para dueño y administrador | Público, dueño o administrador |
| `health` | `GET /health`, `GET /health/ready` | Público (Docker y Nginx) |

En el BFF hay 32 archivos `route.ts` que reflejan esas rutas: cada uno valida el origen, añade el token del usuario y devuelve la respuesta de la API sin cambiarla.

### 3.3 Recorrido de una petición por las capas

Cambiar el precio de un producto desde el panel atraviesa las cuatro capas con un `PATCH`.

**Capa 2, BFF.** El *Route Handler* rechaza peticiones de otro sitio, toma el token de la cookie y reenvía el cuerpo tal cual:

```ts
// frontend/src/app/api/owner/restaurants/[restaurantId]/menu/products/[productId]/route.ts
export async function PATCH(request: Request, context: { params: Promise<{ productId: string; restaurantId: string }> }) {
  if (!isSameOrigin(request)) {
    return invalidOriginResponse();                       // 403 si viene de otro origen
  }
  const { productId, restaurantId } = await context.params;
  return proxyApiResponse(
    await authenticatedApiFetch(                          // pone Authorization: Bearer <access JWT>
      `/api/owner/restaurants/${encodeURIComponent(restaurantId)}/menu/products/${encodeURIComponent(productId)}`,
      { body: await request.text(), headers: { 'content-type': 'application/json' }, method: 'PATCH' },
      'OWNER',                                            // exige el rol de dueño
    ),
  );
}
```

**Capa 3, API.** El controlador REST declara el verbo y la ruta, valida los parámetros y el cuerpo, y delega en el caso de uso. Antes, los guards globales ya verificaron el JWT, el rol y la pertenencia del restaurante (sección 6):

```ts
// backend/src/menu-management/menu-management.controller.ts
@Controller('owner/restaurants/:restaurantId/menu')
@Roles(AuthRole.OWNER)
export class MenuManagementController {
  @Patch('products/:productId')
  async editProduct(
    @CurrentPrincipal() principal: AuthPrincipal,
    @Param('restaurantId', new ParseUUIDPipe({ version: '4' })) restaurantId: string,
    @Param('productId', new ParseUUIDPipe({ version: '4' })) productId: string,
    @Body() input: UpdateProductDto,                       // class-validator: solo campos conocidos
  ): Promise<PublishedMenu> {
    return this.handle(() => this.updateProduct.execute({ ...input, principal, productId, restaurantId }));
  }
}
```

**Capa 4, datos.** El caso de uso `UpdateProduct` aplica las reglas (precio válido, producto del mismo restaurante) y llama al puerto `ProductManagementRepository`, cuyo adaptador Prisma escribe en PostgreSQL. La respuesta, la carta en borrador actualizada, vuelve por el mismo camino.

### 3.4 Validación y códigos de estado

Un `ValidationPipe` global con `whitelist` y `forbidNonWhitelisted` rechaza cualquier campo que el DTO no declare, y `ParseUUIDPipe` rechaza identificadores mal formados antes de llegar al caso de uso. Los errores del dominio tienen un código propio, y una sola pieza de `presentation` por módulo los traduce a HTTP:

| Código | Cuándo | Ejemplo |
|---|---|---|
| `200 OK` | Lectura o modificación correcta | `GET .../menu`, `PATCH .../products/{id}` |
| `201 Created` | Recurso creado | `POST /backoffice/restaurants`, `POST .../categories` |
| `204 No Content` | Acción sin cuerpo de respuesta | `POST /auth/logout`, `POST /restaurants/public/{slug}/view` |
| `400 Bad Request` | Cuerpo o parámetros inválidos | Un campo que el DTO no declara |
| `401 Unauthorized` | Sin token, token vencido o sesión revocada | Petición sin `Authorization` |
| `403 Forbidden` | Rol equivocado o restaurante ajeno | Un dueño que pide el restaurante de otro |
| `404 Not Found` | Recurso inexistente o no publicado | Carta de un restaurante deshabilitado o eliminado |
| `409 Conflict` | Conflicto con el estado actual | Correo de dueño ya registrado |
| `413 Payload Too Large` | Archivo por encima del límite | CSV de más de 20 MB |

### 3.5 Evidencia

Las tres figuras siguientes son un ciclo completo ejecutado con `curl` contra la API real (`http://127.0.0.1:3001/api`). Se creó un restaurante de demostración y al final se eliminó. Las contraseñas y el correo del administrador aparecen ocultos, y los tokens, recortados.

**Figura 3.** Login del administrador, alta de un restaurante con `POST` (`201 Created`, devuelve el `id` y el `slug` generados) y login del dueño nuevo:

![REST: login y creación de recursos](img/informe-final/01-rest-crear.png)

**Figura 4.** CRUD de un producto con el token del dueño: `POST` crea la categoría y el producto (`201`), `GET` lee la carta, `PATCH` cambia el precio de 35.00 a 38.50 y `DELETE` lo elimina (`200`, la carta vuelve sin productos):

![REST: crear, leer, actualizar y borrar](img/informe-final/02-rest-crud.png)

**Figura 5.** Los errores que la API devuelve y la limpieza:

- un campo no declarado responde `400` con «property color should not exist»;
- sin token, `401`;
- con el token del administrador en una ruta de dueño, `403` («Insufficient permissions»);
- con el token del dueño sobre un restaurante ajeno, `403` («Restaurant access denied»): la defensa contra IDOR;
- el administrador elimina el restaurante y su carta pública pasa a `404`.

![REST: validación, autorización y limpieza](img/informe-final/03-rest-errores.png)

### 3.6 Pruebas

| Prueba | Qué verifica |
|---|---|
| `*-http.errors.spec.ts` (uno por módulo) | Cada error del dominio se traduce al código HTTP y al `code` esperados |
| Specs de `application/` (por ejemplo `create-restaurant.spec.ts`, `menu-management.validation.spec.ts`) | Las reglas de cada caso de uso, con repositorios simulados y sin base de datos |
| [`phase-five-menu-management.spec.ts`](../tests/e2e/phase-five-menu-management.spec.ts) (E2E) | Categorías y productos de punta a punta, por el BFF y contra la base real |
| [`security-session-idor.spec.ts`](../tests/e2e/security-session-idor.spec.ts) (E2E) | Un dueño no puede leer ni modificar recursos de otro restaurante |
| [`csv-files.spec.ts`](../tests/e2e/csv-files.spec.ts) (E2E) | `PUT` y `GET` del CSV, con `400`, `403` y `413` |

---

## 4. Web Workers

### 4.1 Qué resuelve

JavaScript corre en un solo hilo por página, el mismo que pinta y atiende clics. Un **Web Worker** ejecuta código en otro hilo: se crea con `new Worker`, se comunica solo por mensajes (`postMessage`), no toca el DOM y se detiene con `terminate()`. No hace el trabajo más rápido, pero evita que la página se congele mientras lo hace.

En `/admin/csv` el dueño abre un CSV de ventas de hasta 20 MB, que puede venir de Excel en español (punto y coma y Windows-1252). Detectar la codificación, interpretar cientos de miles de filas, ordenarlas y buscar en ellas son bloques de trabajo que, en el hilo de la página, la dejarían sin responder durante cientos de milisegundos. Todo eso ocurre en el worker; la página solo recibe la página de 50 filas que muestra.

### 4.2 Dónde está

| Pieza | Archivo | Qué hace |
|---|---|---|
| Creación | [`create-csv-worker.ts`](../frontend/src/app/admin/csv/create-csv-worker.ts) | `new Worker(new URL('./csv.worker.ts', import.meta.url), { name: 'csv-worker', type: 'module' })` |
| Worker | [`csv.worker.ts`](../frontend/src/app/admin/csv/csv.worker.ts) | Solo conecta los mensajes con el motor |
| Motor | [`csv-engine.ts`](../frontend/src/app/admin/csv/csv-engine.ts) | Lee por trozos, detecta codificación y separador, guarda las filas, ordena y busca |
| Protocolo | [`csv-protocol.ts`](../frontend/src/app/admin/csv/csv-protocol.ts) | Tipos de los mensajes en cada dirección |
| Página | [`csv-viewer.tsx`](../frontend/src/app/admin/csv/csv-viewer.tsx) | Envía `open` y `query`, pinta progreso y tabla, cancela con `terminate()` |
| Analizador | [`lib/csv/`](../frontend/src/lib/csv/) | Parser RFC 4180 incremental, detección y consultas |

### 4.3 El protocolo de mensajes

La página y el worker solo intercambian mensajes pequeños y tipados:

```ts
// frontend/src/app/admin/csv/csv-protocol.ts
/** Lo que la página pide al worker. */
export type CsvWorkerRequest =
  | { options: CsvOptions; source: CsvSource; type: 'open' }
  | { query: CsvQuery; requestId: number; type: 'query' };

/** Lo que el worker responde. */
export type CsvWorkerResponse =
  | { bytesRead: number; rows: number; totalBytes: number | null; type: 'progress' }
  | { columns: string[]; delimiter: CsvDelimiter; elapsedMs: number; encoding: CsvEncoding;
      rowCount: number; type: 'ready'; warningCount: number }
  | { page: CsvPage; requestId: number; type: 'page' }
  | { reason: CsvFailure; type: 'failed' };
```

```ts
// frontend/src/app/admin/csv/csv.worker.ts
const scope = self as unknown as DedicatedWorkerScope;
const engine = createCsvEngine((response) => scope.postMessage(response));

scope.addEventListener('message', (event) => {
  void engine.handle(event.data);
});
```

El recorrido completo es:

1. La página crea el worker y le envía `open` con el archivo elegido o la URL del CSV guardado del restaurante.
2. El worker lee el archivo por trozos, mira los primeros 64 KiB para decidir codificación y separador, y envía `progress` a medida que avanza.
3. Al terminar, envía `ready` con las columnas, el total de filas y los avisos.
4. Cada vez que el dueño cambia de página, ordena o busca, la página envía `query` con un `requestId`, y el worker responde `page` solo con esas 50 filas. Una respuesta con un `requestId` viejo se descarta.
5. **Cancelar**, elegir otro archivo o salir de la página llama a `terminate()`, que detiene el worker al instante.

### 4.4 Mediciones

Chromium sin interfaz contra la compilación de producción en Compose, mediana de 3 corridas por archivo:

| Archivo | Filas | Hasta ver la tabla | Mayor retraso del hilo principal |
|---|---|---|---|
| 1 MB | 17 459 | 47 ms | 30 ms |
| 5 MB | 87 326 | 149 ms | 10 ms |
| 20 MB | 347 550 | 448 ms | 33 ms |

En las nueve corridas, el hilo de la página nunca se atrasó más de 36 ms. Con las 347 550 filas, ordenar tarda unos 0,37 s y la primera búsqueda unos 0,8 s: en el hilo de la página serían entre 20 y 50 fotogramas sin pintar.

### 4.5 Evidencia

**Figura 6.** Un CSV de Excel en español de 12 000 filas: separador y codificación detectados, aviso por filas con una columna de más y una celda con salto de línea entre comillas:

![Visor de CSV en escritorio](img/csv-web-workers/01-visor-escritorio.png)

**Figura 7.** Un archivo de 19,9 MB mientras el worker lo lee, con **Cancelar** disponible:

![Progreso de lectura](img/csv-web-workers/04-progreso.png)

**Figura 8.** Búsqueda «aji», sin tilde, y orden por total descendente; cada fila conserva su número de línea original:

![Orden y búsqueda](img/csv-web-workers/03-orden-busqueda.png)

**Figura 9.** Chrome DevTools con un punto de interrupción en el worker. **Hilos** muestra «csv-worker» en pausa y «Principal» activo; `event.data` es la pregunta por la página 3, y la página sigue mostrando «Página 2 de 240» mientras espera:

![DevTools: el worker en pausa](img/csv-web-workers/07-devtools-worker.png)

### 4.6 Pruebas

| Prueba | Qué verifica |
|---|---|
| `parser.test.ts`, `detect.test.ts`, `query.test.ts` | Comillas y saltos de línea, el mismo resultado con cualquier tamaño de trozo, UTF-8 frente a Windows-1252, orden y búsqueda sin tildes |
| [`csv-engine.test.ts`](../frontend/src/app/admin/csv/csv-engine.test.ts) | El motor en Node, sin worker: detección, progreso, descarga del CSV guardado y fallos |
| [`csv-viewer.test.tsx`](../frontend/src/app/admin/csv/csv-viewer.test.tsx) | La pantalla con un worker falso: ordenar, guardar, **Cancelar** y el límite de 20 MB |
| [`csv-viewer.spec.ts`](../tests/e2e/csv-viewer.spec.ts) (E2E) | Con el worker real en escritorio, Android e iPhone |

El detalle está en el anexo [`csv-web-workers.md`](csv-web-workers.md).

---

## 5. Llamadas asíncronas

### 5.1 Qué son

Una llamada asíncrona inicia una operación lenta, como una petición de red, y devuelve enseguida una **promesa** del resultado. El hilo queda libre mientras espera, y el resultado se procesa cuando llega. `async/await` permite escribir ese flujo en orden de lectura: `await` suspende la función sin bloquear la página.

El sistema usa llamadas asíncronas en todas sus capas: cada *Route Handler* del BFF espera a la API, la API espera a PostgreSQL y a Gemini, y el navegador espera a sus servicios. Este informe muestra el caso que el enunciado pide ver en JavaScript del navegador.

| Dónde | Qué espera | Técnica |
|---|---|---|
| `/admin/countries` | Regiones, países y detalle desde countries.dev | `fetch` + `async/await`, tres llamadas encadenadas, `AbortController` |
| Perfil, tarjeta «Clima ahora» | Coordenadas y clima desde Open-Meteo | `fetch` + `async/await` (sección 7.4) |
| `/admin/menu` | Etapas reales de la digitalización | WebSocket, mensajes que llegan sin pedirlos (sección 7.5) |
| `/admin/stream` | Productos uno a uno en NDJSON | `ReadableStream` leído por partes con `getReader()` ([`lib/ndjson.ts`](../frontend/src/lib/ndjson.ts)) |
| Todas las pantallas del panel | La API, a través del BFF | `fetch` a los *Route Handlers* |

### 5.2 La cadena de tres llamadas

`/admin/countries` muestra la bandera, la capital y los idiomas de un país. Cada llamada depende de la anterior:

1. `GET /regions` llena la primera lista.
2. Al elegir una región, `GET /region/{region}` llena la lista de países.
3. Al elegir un país, `GET /alpha/{código}` trae su detalle.

```ts
// frontend/src/lib/countries.ts
async function requestJson(url: string, signal?: AbortSignal): Promise<unknown> {
  const response = await fetch(url, { signal });
  if (!response.ok) throw new CountriesUnavailableError(`countries.dev answered ${response.status}`);
  return response.json();
}

export async function fetchRegions(signal?: AbortSignal): Promise<string[]> {
  return parseRegions(await requestJson(`${COUNTRIES_API}/regions`, signal));
}

export async function fetchCountries(region: string, signal?: AbortSignal): Promise<CountrySummary[]> {
  return parseCountries(await requestJson(regionUrl(region), signal));
}
```

Cada respuesta se valida antes de usarla (`parseRegions`, `parseCountries`, `parseCountry`): una respuesta con otra forma se trata como un error y no rompe la pantalla.

### 5.3 Cancelar lo que ya no sirve

Si el dueño elige Europa y, antes de que responda, elige Asia, la respuesta de Europa no debe aparecer. El *hook* `useRemote` cancela la llamada anterior con `AbortController` cada vez que cambia la entrada:

```tsx
// frontend/src/app/admin/countries/countries-explorer.tsx
useEffect(() => {
  if (input === null || key === null) return;
  const controller = new AbortController();
  load(input, controller.signal).then(
    (value) => setResult({ key, state: { status: 'ready', value } }),
    () => {
      // Una llamada cancelada no es un fallo: otra más nueva ocupó su lugar.
      if (!controller.signal.aborted) setResult({ key, state: { status: 'error' } });
    },
  );
  return () => controller.abort();
}, [input, key, load]);
```

Cada lista tiene cuatro estados: en espera, cargando, lista y error. El error dice qué llamada falló y ofrece **Reintentar**. La región y el país elegidos se recuerdan en `localStorage`.

### 5.4 Evidencia

**Figura 10.** Bolivia: bandera, nombre nativo, capital y sus tres idiomas, cada uno con su nombre en esa lengua:

![Tabla de Bolivia](img/llamadas-asincronas/04-tabla-bolivia.png)

**Figura 11.** Con countries.dev inalcanzable (simulado), la vista dice qué llamada falló y ofrece **Reintentar**:

![Error con reintento](img/llamadas-asincronas/06-error-reintentar.png)

**Figura 12.** Chrome DevTools, panel Red: `regions`, `Americas` y `BOL`, en ese orden, de tipo `fetch`, con estado 200 e iniciadas por el código de la página:

![DevTools: las tres llamadas](img/llamadas-asincronas/07-devtools-red.png)

**Figura 13.** Se eligió Europa y, antes de que respondiera, Asia. La llamada de Europa queda «(cancelado)» y solo la de Asia llega a la lista:

![DevTools: llamada cancelada](img/llamadas-asincronas/08-devtools-cancelada.png)

### 5.5 Pruebas

| Prueba | Qué verifica |
|---|---|
| [`countries.test.ts`](../frontend/src/lib/countries.test.ts) | URLs, validación de las respuestas y errores |
| [`countries-explorer.test.tsx`](../frontend/src/app/admin/countries/countries-explorer.test.tsx) | La cadena de tres llamadas, la cancelación, **Reintentar** y `localStorage` |
| [`countries.spec.ts`](../tests/e2e/countries.spec.ts) (E2E) | La vista real con countries.dev interceptado por `page.route` |

El detalle está en el anexo [`llamadas-asincronas.md`](llamadas-asincronas.md).

---

## 6. Autenticación con JWT

### 6.1 Qué es un JWT

Un **JSON Web Token** es un texto de tres partes separadas por puntos: cabecera, contenido (*claims*) y firma. La API firma el contenido con un secreto; quien recibe el token puede comprobar, sin consultar a nadie, que nadie lo alteró y que no venció. Por eso encaja con REST: cada petición trae su propia credencial y el servidor no necesita guardar sesión en memoria.

### 6.2 Emisión

`POST /auth/login` recibe correo, contraseña y rol. La API compara la contraseña con su hash Argon2id, abre una fila en `AuthSession` y devuelve dos tokens:

| Token | Vigencia | Secreto | Para qué |
|---|---|---|---|
| *Access token* | 15 min (900 s) | `JWT_ACCESS_SECRET` | Acompaña cada petición en `Authorization: Bearer` |
| *Refresh token* | 7 días (604 800 s) | `JWT_REFRESH_SECRET` | Pide un par nuevo en `POST /auth/refresh` |

| *Claim* | Contenido |
|---|---|
| `sub` | Id de la cuenta |
| `role` | `OWNER` o `ADMIN` |
| `sid` | Id de la sesión en `AuthSession` |
| `typ` | `access` o `refresh`, para que uno no se use como el otro |
| `jti` | Id único del token |
| `iss`, `aud` | Emisor y audiencia esperados |
| `iat`, `exp` | Emisión y vencimiento |

Los dos se firman con HS256 y con secretos distintos, y `validateEnvironment` exige que cada secreto tenga al menos 32 caracteres antes de arrancar la API.

### 6.3 Verificación en cada petición

`AccessTokenGuard` se aplica de forma global, así que **toda ruta es privada salvo que se marque `@Public()`**:

```ts
// backend/src/auth/presentation/access-token.guard.ts
async canActivate(context: ExecutionContext): Promise<boolean> {
  const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [context.getHandler(), context.getClass()]);
  if (isPublic) return true;

  const request = context.switchToHttp().getRequest<AuthenticatedRequest>();
  const token = this.extractBearerToken(request.headers.authorization);   // /^Bearer ([^\s]+)$/i
  if (!token) {
    throw problemException(UnauthorizedException, 'Authentication required', { code: 'SESSION_EXPIRED' });
  }
  request.auth = await this.auth.authenticateAccessToken(token);           // firma, emisor, tipo y sesión viva
  return true;
}
```

La verificación fija el algoritmo (`algorithms: ['HS256']`), el emisor y la audiencia, comprueba que `typ` sea `access` y que la sesión `sid` siga abierta. Después actúan dos guards más:

- **`RolesGuard`** compara el `role` del token con el `@Roles(...)` de la ruta: un administrador no entra a `/owner/...` ni un dueño a `/backoffice/...`.
- **`OwnerRestaurantGuard`** se aplica a toda ruta con `:restaurantId` y comprueba en `RestaurantOwner` que ese restaurante sea del dueño. Es la defensa contra IDOR que se ve en la figura 5.

### 6.4 Renovación, revocación y cierre de sesión

- **Rotación.** Cada `POST /auth/refresh` entrega un par nuevo e invalida el *refresh token* usado.
- **Detección de reutilización.** Si alguien presenta un *refresh token* ya usado, la API supone que fue robado y revoca toda la sesión: también deja de valer el *access token* recién emitido.
- **Logout.** `POST /auth/logout` cierra la sesión y deja inservible su *access token* aunque no haya vencido.
- **Cambio de contraseña.** Cambiar o restablecer una contraseña revoca todas las sesiones de esa cuenta.

### 6.5 El JWT en el navegador

El navegador nunca ve los tokens. Al iniciar sesión, el BFF los guarda en tres cookies `HttpOnly`, `SameSite=Strict` y, en producción, `Secure` (`sirio_access`, `sirio_refresh`, `sirio_role`), que el JavaScript de la página no puede leer. En cada petición, `authenticatedApiFetch` convierte la cookie en la cabecera `Bearer` y, si la API responde `401`, renueva el par una vez:

```ts
// frontend/src/lib/api-server.ts (resumido)
let response = await apiFetch(path, accessToken, init);         // Authorization: Bearer <access>
if (response.status !== 401) return response;

const refreshed = await fetch(`${apiInternalUrl()}/api/auth/refresh`, {
  body: JSON.stringify({ refreshToken }), method: 'POST', /* … */
});
if (!refreshed.ok) { await clearSessionCookies(); return response; }

const tokens = (await refreshed.json()) as TokenResponse;
if (tokens.principal.role !== requiredRole) { /* 403 ROLE_MISMATCH */ }
// guarda las cookies nuevas y reintenta la petición original una sola vez
```

### 6.6 Evidencia

**Figura 14.** Login y *bearer token*: el login devuelve `tokenType` `Bearer` y duraciones de 900 s y 604 800 s; con el token, `GET /auth/me` responde `200`; sin token o con la firma alterada, `401`; con un token de dueño en una ruta de administrador, `403`:

![Login y Bearer token](img/autenticacion-jwt/01-login-bearer.png)

**Figura 15.** El *access token* por dentro: tres partes, cabecera `HS256` y los *claims* `role`, `sid`, `typ`, `iss`, `aud`, `sub` y `jti`, con 900 s de vigencia:

![El token por dentro](img/autenticacion-jwt/02-token-por-dentro.png)

**Figura 16.** Refresh, reutilización y logout: el refresh entrega un token distinto; reutilizar el anterior responde «Refresh token reuse detected» y revoca la sesión; un logout (`204`) deja inservible el *access token*:

![Refresh, reutilización y logout](img/autenticacion-jwt/03-refresh-logout.png)

**Figura 17.** El navegador tras iniciar sesión: las tres cookies son `HttpOnly` y `SameSite=Strict`, `document.cookie` está vacío y ninguna petición de la página lleva la cabecera `Authorization`:

![El navegador](img/autenticacion-jwt/04-navegador.png)

### 6.7 Pruebas

| Prueba | Qué verifica |
|---|---|
| [`jwt-token.service.spec.ts`](../backend/src/auth/infrastructure/jwt-token.service.spec.ts) | Firma separada de *access* y *refresh*; un tipo confundido, otro emisor u otro secreto se rechazan |
| [`auth.service.spec.ts`](../backend/src/auth/application/auth.service.spec.ts) | Login, rotación, detección de reutilización, logout y revocación al cambiar la contraseña |
| [`authorization.guards.spec.ts`](../backend/src/auth/presentation/authorization.guards.spec.ts) | `AccessTokenGuard`, `RolesGuard` y rutas públicas |
| [`phase-one-auth.spec.ts`](../tests/e2e/phase-one-auth.spec.ts) (E2E) | Login, `me`, refresh y logout contra la API real |
| [`security-session-idor.spec.ts`](../tests/e2e/security-session-idor.spec.ts) (E2E) | Cookies seguras, sesión revocada e IDOR |

El detalle está en el anexo [`autenticacion-jwt.md`](autenticacion-jwt.md).

---

## 7. Tecnologías del parcial

El informe del parcial ([`informe.md`](informe.md)) explica en detalle estas tecnologías, que siguen funcionando en el proyecto final. Las citas con archivo y línea están en [`checklist-academico.md`](checklist-academico.md).

### 7.1 Componentes con y sin estado

| | Con estado | Sin estado |
|---|---|---|
| Ejemplos | `LoginForm`, `PasswordField` | `Card`, `StatusPill` |
| Guarda información propia | Sí, con `useState` | No: es una función pura de sus *props* |
| Responsabilidad | Coordina la interacción (envío, errores, «Mostrar» contraseña) | Presenta información con un aspecto coherente |

Los componentes con estado son pocos y concentran la interacción; los sin estado forman la mayor parte de la interfaz y viven en `frontend/src/components/`.

### 7.2 Internacionalización con menú desplegable

Toda la interfaz está en español e inglés. El menú desplegable `LanguageSwitcher` envía el idioma a un *Route Handler* que valida el origen y escribe la cookie `sirio-locale`; el servidor marca `<html lang>` y los componentes leen sus textos con `useCopy`. No hay prefijo de idioma en la URL, porque el QR impreso apunta a una dirección fija, y el contenido que escribe el dueño nunca se traduce.

![Página de inicio en español con el selector de idioma](img/informe/01-landing-es.png)

*Figura 18. La página de inicio en español, con el selector de idioma.*

### 7.3 Validación con expresiones regulares

Las reglas del correo y de la contraseña viven en `shared/src/credentials-policy.ts`, así que el formulario y la API validan con la misma expresión:

```ts
const EMAIL_PATTERN = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
const PASSWORD_POLICY_PATTERN = /^(?=.*\p{Ll})(?=.*\p{Lu})(?=.*\p{Nd})/su;   // minúscula, mayúscula y dígito, en cualquier orden
```

![Aviso de correo inválido](img/informe/03-login-correo-invalido.png)

*Figura 19. El formulario de acceso avisa del correo inválido antes de enviar nada.*

### 7.4 Servicio externo desde el frontend

La tarjeta «Clima ahora» del perfil llama a Open-Meteo desde el navegador: primero busca las coordenadas de la ciudad del restaurante y después el clima actual, con `fetch` y `async/await`.

![Perfil del dueño con la tarjeta del clima](img/informe/07-clima-perfil.png)

*Figura 20. El perfil del dueño con la tarjeta «Clima ahora».*

### 7.5 Tiempo real con WebSocket

La digitalización con Gemini puede tardar minutos si hay reintentos. La API informa cada etapa real (fotos recibidas, Gemini leyendo con el número de intento, validación, guardado y resultado) por el WebSocket `/api/realtime`. El handshake se autentica con la misma cookie `sirio_access` y el rol `OWNER`, y verifica el `Origin`.

![Panel de progreso en escritorio](img/websocket/01-panel-escritorio.png)

*Figura 21. El panel de progreso con las etapas reales que llegan por el WebSocket.*

---

## 8. Pruebas

Las pruebas unitarias se ejecutaron el 3 de diciembre de 2026 con `pnpm test`:

| Paquete | Suites | Pruebas | Resultado |
|---|---|---|---|
| `@sirio/shared` | 5 | 77 | Todas pasan |
| `@sirio/api` (backend) | 48 | 264 | Todas pasan |
| `@sirio/web` (frontend) | 38 | 355 | Todas pasan |
| **Total** | **91** | **696** | **Todas pasan** |

La suite E2E corre contra el stack real de Docker Compose, en serie, con Playwright. Se ejecutó el perfil de escritorio con todas las specs salvo `phase-four-menu-digitization`, que llama a Gemini de verdad con un límite de 120 s:

| Ejecución | Pruebas | Resultado |
|---|---|---|
| E2E, perfil `desktop-chromium` (21 specs) | 70 | 66 pasan y 4 se omiten |

Las 4 omitidas son las de `owner-panel-responsive.spec.ts`, que se saltan a propósito en pantallas de 1024 px o más porque verifican la barra inferior del panel en el teléfono; corren en los perfiles móviles. Las specs cubren las cuatro tecnologías de este informe: REST y JWT (`phase-one-auth`, `phase-five-menu-management`, `security-session-idor`), Web Workers (`csv-viewer`) y llamadas asíncronas (`countries`, `owner-weather`).

![Pruebas unitarias y E2E](img/informe-final/04-pruebas.png)

*Figura 22. Resumen de la ejecución de las pruebas unitarias de los tres paquetes y de la suite E2E de escritorio.*

---

## 9. Despliegue

El sistema completo se levanta con Docker Compose. Cada capa corre en su propio contenedor:

| Servicio | Imagen | Capa | Expuesto |
|---|---|---|---|
| `nginx` | Nginx | Puerta de entrada: límite de cuerpo, cabeceras y WebSocket | Puerto 80, el único público |
| `web` | `frontend/Dockerfile` (Next.js standalone) | Presentación y BFF | Solo en la red interna |
| `api` | `backend/Dockerfile` (NestJS) | Negocio; aplica las migraciones al arrancar | Solo en la red interna (`api-internal`) |
| `postgres` | `postgres:17-bookworm` | Datos | Solo en la red interna (`postgres-internal`) |

Los volúmenes `postgres_data` y `uploads_data` conservan la base y los archivos entre reinicios. En desarrollo, `compose.dev.yml` publica los puertos solo en `127.0.0.1`. En producción el proyecto se despliega en Dokploy, que asigna el dominio al servicio `nginx` ([`dokploy.md`](dokploy.md)).

```powershell
pnpm compose:dev        # levanta las cuatro capas en local
pnpm compose:dev:down   # las detiene sin borrar los volúmenes
```

---

## 10. Conclusiones

- **La arquitectura en n capas** no es solo un diagrama: las cuatro capas corren en contenedores separados y la red impide saltarse el BFF. Dentro de la API, la arquitectura hexagonal mantiene las reglas de negocio libres de NestJS y Prisma, y eso permite probarlas sin base de datos.
- **Los servicios REST** dan a cada recurso una URL, un verbo y un código de estado con significado. La validación con lista blanca y la traducción centralizada de errores hacen que la API responda siempre con la misma forma, como se ve en el ciclo de las figuras 3 a 5.
- **Los Web Workers** mantienen fluida la página mientras se leen archivos de 20 MB: el hilo principal no se atrasó más de 36 ms y el trabajo pesado quedó en otro hilo, visible en DevTools.
- **Las llamadas asíncronas** encadenan tres peticiones sin bloquear la interfaz, y `AbortController` evita que una respuesta tardía muestre datos que ya no corresponden.
- **JWT** autentica cada petición sin estado en el servidor, pero con sesiones revocables: rotación del *refresh token*, detección de reutilización y cierre de sesión real. Guardar los tokens en cookies `HttpOnly` y firmar las peticiones desde el BFF los deja fuera del alcance del JavaScript del navegador.
- **Las tecnologías del parcial** siguen funcionando y se apoyan en las nuevas: el WebSocket usa la misma cookie de sesión, y el servicio externo es otro ejemplo de llamada asíncrona.

---

## 11. Anexos

| Documento | Contenido |
|---|---|
| [`informe.md`](informe.md) | Informe del parcial: n capas, componentes, i18n, expresiones regulares, servicio externo y WebSocket |
| [`checklist-academico.md`](checklist-academico.md) | Citas exactas, con archivo y línea, de cada requisito del parcial |
| [`csv-web-workers.md`](csv-web-workers.md) | Visor de CSV con Web Workers: diseño, mediciones y pruebas |
| [`llamadas-asincronas.md`](llamadas-asincronas.md) | `/admin/countries`: cadena de llamadas, cancelación y evidencia en DevTools |
| [`autenticacion-jwt.md`](autenticacion-jwt.md) | JWT de punta a punta con evidencia de terminal y navegador |
| [`websocket.md`](websocket.md) | Progreso real de la digitalización por WebSocket |
| [`stream-objetos.md`](stream-objetos.md) | Stream de objetos NDJSON en `/admin/stream` |
| [`pruebas-paralelas.md`](pruebas-paralelas.md) | Ejecución paralela de Playwright con workers y shards |
| [`dokploy.md`](dokploy.md) | Despliegue en Dokploy |
| [`README.md`](../README.md) | Contrato funcional de cada fase y lista completa de endpoints |
