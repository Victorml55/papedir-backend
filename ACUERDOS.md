# Acuerdos del equipo — PaPedir

Proyecto compartido entre **Tópicos Avanzados de Desarrollo Web** y **Desarrollo de Aplicaciones Móviles** (TecNM Celaya).

| Integrante | No. de control | Rol en el proyecto |
|---|---|---|
| Mendoza Lara Victor Manuel | 22030872 | Backend + Web de Administración y Soporte |
| Mandujano Ávila Omar | 22031401 | App Cliente + App Tienda (Flutter) |
| Quintana Lazgare Dennis Adrián | 22030053 | App Repartidor + paquete `core` (Flutter) |

Este documento se acepta por los tres integrantes. Cualquier cambio se propone por Pull Request y necesita la aprobación de los otros dos.

**Documentos del proyecto:**

| Documento | Contenido |
|---|---|
| *PaPedir — Definición del proyecto* (compartido) | Contexto, **reglas de negocio**, funcionalidades por app, identidad visual, cronograma |
| `docs/openapi.yaml` | Contrato de la API: cada endpoint, campos, respuestas y códigos de error |
| `ACUERDOS.md` (este) | Cómo trabajamos: convenciones, tiempo real, Git, definición de terminado |

Si una regla de negocio de la Definición y el contrato no coinciden, se corrige el contrato.

---

## 1. Arquitectura

```
App Cliente (Flutter)     ─┐
App Tienda (Flutter)      ─┤
App Repartidor (Flutter)  ─┼──→ API NestJS (Render) ──→ PostgreSQL + PostGIS (Supabase)
Web Admin/Soporte (React) ─┘          │
                                      ├─ Socket.IO (tiempo real)
                                      └─ Firebase Cloud Messaging (push)
```

| Pieza | Tecnología | Despliegue |
|---|---|---|
| API | Node.js + NestJS (TypeScript), TypeORM | Render (Web Service) |
| Base de datos | PostgreSQL + PostGIS | Supabase (solo como base de datos) |
| Tiempo real | Socket.IO | Render (mismo servicio que la API) |
| Push | Firebase Cloud Messaging | — |
| Web admin/soporte | React + Vite + TypeScript | Vercel (Root Directory = `web`) |
| Apps móviles | Flutter (Dart 3.6+), Riverpod, dio | APK (`flutter build apk --release`) |
| Mapas (apps) | Google Maps nativo (`google_maps_flutter`) | — |
| Login de las apps | Firebase Authentication (Google, GitHub, correo) | — |
| Preferencias y foto de perfil | Cloud Firestore y Firebase Storage | — |
| Pagos | Stripe (modo prueba) | — |

### Regla de oro

**Ninguna app ni la web accede directo a la base de datos.** Todo pasa por la API.

- Prohibido usar `supabase_flutter`, `supabase-js` o cualquier credencial de Supabase en el repo `papedir-frontend`.
- La única configuración que conocen los clientes es la URL de la API (`API_URL` / `VITE_API_URL`).
- La `DATABASE_URL` y el `JWT_SECRET` solo viven en las variables de entorno de Render y en el `.env` local del backend.
- La única llave permitida en las apps es la del proveedor de mapas, restringida por `applicationId`.

**Excepción (Firebase, solo datos que no son del negocio):** las apps sí usan directo **Firestore** para las preferencias del usuario y **Firebase Storage** para su foto de perfil, siempre con reglas de seguridad por usuario. Pedidos, tiendas, productos, dinero y todo lo demás sigue pasando por la API. La justificación está en la sección 13.

---

## 2. Repositorios

### `papedir-backend` (dueño: Victor)

```
papedir-backend/
├── src/
│   ├── auth/  usuarios/  direcciones/  tiendas/  categorias/  productos/
│   ├── pedidos/  repartidor/  tickets/  soporte/  admin/  uploads/
│   └── realtime/            (gateway Socket.IO)
├── migrations/
├── docs/
│   └── openapi.yaml         ← CONTRATO (fuente de verdad)
└── .env.example
```

### `papedir-frontend`

```
papedir-frontend/
├── apps/
│   ├── cliente/        (Omar)    applicationId: com.papedir.cliente
│   ├── tienda/         (Omar)    applicationId: com.papedir.tienda
│   └── repartidor/     (Dennis)  applicationId: com.papedir.repartidor
├── packages/
│   └── core/           (Dennis)  código compartido de las 3 apps
├── web/                (Victor)  React admin y soporte
├── docs/
│   └── openapi.yaml    ← copia sincronizada del backend
└── pubspec.yaml        (workspace de Dart)
```

---

## 3. El contrato de la API

El archivo `docs/openapi.yaml` del backend es **la fuente de verdad**. Si algo no está en el contrato, no existe.

### Trabajar contra el mock (desde el día 1)

Mientras el backend no esté listo, las apps consumen un servidor falso que responde según el contrato:

```bash
cd papedir-frontend
npx @stoplight/prism-cli mock docs/openapi.yaml -p 4010
```

| Entorno | URL de la API |
|---|---|
| Mock (Prism) | `http://localhost:4010` (emulador Android: `http://10.0.2.2:4010`) |
| Backend local | `http://localhost:3000/api/v1` (emulador: `http://10.0.2.2:3000/api/v1`) |
| Producción | `https://papedir-api.onrender.com/api/v1` |

En Flutter la URL se inyecta al compilar, nunca se escribe en el código:

```bash
flutter run --dart-define=API_URL=http://10.0.2.2:4010
```

```dart
const apiUrl = String.fromEnvironment('API_URL', defaultValue: 'http://10.0.2.2:4010');
```

El mock acepta cualquier token y devuelve los ejemplos del contrato (montos y coordenadas realistas de Celaya). Para probar errores, fuerza una respuesta con el header `Prefer: code=409`. El modo `--dynamic` genera datos aleatorios (incluso montos negativos); úsalo solo para probar listas largas y textos extremos.

El mock **no guarda estado ni tiene Socket.IO**: sirve para construir pantallas. Los flujos entre apps y el tiempo real se prueban con el backend real desde la semana 5.

**Versión vigente del contrato: 1.12.1** (`info.version` de `docs/openapi.yaml`). Las apps deben trabajar con esa misma copia en `papedir-frontend/docs/openapi.yaml`; si su rama tiene una versión anterior, la actualizan desde `main` antes de programar algo nuevo.

### Cómo se cambia el contrato

1. Quien necesite el cambio abre un **issue** en `papedir-backend` con la etiqueta `contrato`, explicando qué necesita y por qué.
2. Victor actualiza `openapi.yaml` en un PR. Omar y Dennis lo revisan y aprueban.
3. Al hacer merge, se copia el archivo a `papedir-frontend/docs/openapi.yaml` en un PR con el título `chore: sincronizar contrato`.
4. Se avisa en el grupo del equipo.

Reglas:

- **Cambios que no rompen** (agregar un endpoint, un campo opcional en la respuesta): se aprueban rápido.
- **Cambios que rompen** (renombrar o quitar campos, cambiar tipos, hacer obligatorio un campo): requieren acuerdo de los tres antes de programarlos.
- El backend **no se desvía del contrato**. Si la implementación necesita otra forma, primero se cambia el contrato.

---

## 4. Convenciones de la API

| Tema | Acuerdo |
|---|---|
| Prefijo | `/api/v1` |
| Formato | JSON, campos en `camelCase` (en la BD son `snake_case`, eso lo resuelve el backend) |
| IDs | UUID |
| Fechas | ISO 8601 en UTC (`2026-11-09T20:00:00Z`); las apps las convierten a hora local |
| Dinero | MXN, número con 2 decimales. El cliente **nunca** envía precios ni totales de pedidos de la app; los calcula el backend |
| Coordenadas | `{ "lat": 20.5222, "lng": -100.8123 }` |
| Paginación | `?page=1&limit=20` → `{ "data": [...], "meta": { "page", "limit", "total" } }` |
| Auth | Header `Authorization: Bearer <accessToken>` |

### Errores

Todas las respuestas de error tienen la misma forma:

```json
{
  "statusCode": 409,
  "error": "TRANSICION_INVALIDA",
  "message": "El pedido ya fue tomado por otro repartidor",
  "detalles": [{ "campo": "email", "mensaje": "email debe ser un correo válido" }]
}
```

| Código | Significado | Qué hace la app |
|---|---|---|
| 400 | Datos inválidos (`error: "VALIDACION"`) | Mostrar `detalles` junto a cada campo. Desde 1.10.1 los mensajes vienen en español (`"telefono debe tener 10 dígitos"`, `"nombre debe tener como máximo 80 caracteres"`) y `message` incluye el primero (`"Datos inválidos: …"`), así que mostrar `message` ya basta si la pantalla no ubica cada campo |
| 401 | Token expirado o inválido | Llamar `/auth/refresh` una vez y reintentar; si falla, mandar al login |
| 403 | Sin permiso, app equivocada o cuenta baneada | Mostrar `message` y cerrar sesión si está baneado |
| 404 | No existe | Mensaje y regresar |
| 409 | Conflicto con una regla de negocio | Mostrar `message`, refrescar los datos y actuar según `error` (abajo) |
| 500 | Error del servidor | Mensaje genérico y opción de reintentar |

El campo `error` es un código estable; las apps deciden con él, no con el texto de `message`. Los más importantes:

| `error` | Cuándo | Qué hace la app |
|---|---|---|
| `CUENTA_PENDIENTE` | Tienda o repartidor sin aprobar intenta abrir o conectarse | Pantalla "Tu cuenta está en revisión" |
| `FUERA_DE_COBERTURA` | Destino a más de 8 km de la tienda | Pedir otra dirección |
| `PEDIDO_MINIMO` / `PEDIDO_MAXIMO_EFECTIVO` | Menos de $50 de productos / más de $1,500 de total | Aviso en el carrito |
| `PEDIDO_YA_TOMADO` | Otro repartidor lo tomó primero | Quitarlo del mapa |
| `VIAJE_LLENO` / `NO_ENCADENABLE` | Ya lleva 4 pedidos / el pedido queda lejos de su ruta | Aviso y quitarlo del mapa |
| `FUERA_DE_RANGO` | Marca de llegada a más de 150 m | "Acércate a la ubicación" |
| `CODIGO_INCORRECTO` | El código de entrega no coincide | Pedirlo de nuevo |
| `TRANSICION_INVALIDA` | El estado ya cambió (otro actor o soporte) | Refrescar el pedido |
| `CUENTA_BLOQUEADA` | 5 contraseñas equivocadas seguidas; dura 15 min | Ofrecer "¿Olvidaste tu contraseña?" |
| `CODIGO_INVALIDO` | Código de correo incorrecto, vencido o ya usado | Pedir que lo revise o enviar otro |
| `PASSWORD_INCORRECTA` | Contraseña actual equivocada al cambiarla o al eliminar la cuenta | Marcar el campo |
| `TIENE_PEDIDOS_ACTIVOS` | Quiere eliminar su cuenta con pedidos en curso | Aviso: terminar o cancelar primero |
| `TIENDA_CERRADA` | Tienda cerrada, en pausa o fuera de horario | Mostrar `message` y regresar al listado |
| `DOCUMENTO_APROBADO` | Quiere reemplazar un documento ya aprobado | Aviso: pedirlo a soporte |
| `LIMITE_SUCURSALES` | Ya tiene 10 tiendas, contando sus solicitudes en revisión | Aviso |
| `DEUDA_EXCEDIDA` | Su cartera pasó el límite de deuda: el repartidor no puede conectarse ni tomar pedidos, la tienda no puede abrir ni aceptar, el cliente no puede pagar en efectivo | Mostrar `message` y llevar a la pantalla de cartera |
| `SALDO_CAMBIO` | La cartera del cliente cambió entre cotizar y confirmar | Volver a cotizar |
| `CUPON_INVALIDO` | Cupón inexistente, vencido, agotado, ya usado o con compra mínima | Mostrar `message` junto al campo del cupón |
| `CHAT_CERRADO` | Chat de un pedido que ya no está en camino | Deshabilitar el chat |
| `REGISTRO_REQUERIDO` | Primera vez con Firebase | Mostrar "Completa tu registro" (teléfono, términos, datos de la tienda) |
| `CORREO_NO_VERIFICADO` | Cuenta de correo de Firebase sin verificar | Pantalla "Revisa tu correo" con botón Reenviar |
| `FOTO_DEL_PROVEEDOR` | Cuenta de Google/GitHub quiere cambiar su foto | Ocultar el botón (usar `puedeCambiarFoto`) |
| `CUENTA_FIREBASE` | Cuenta de Firebase usando rutas de contraseña de PaPedir | Usar el SDK de Firebase |
| `PAGO_PENDIENTE` (402) | La tarjeta no se ha confirmado | Volver a mostrar el formulario de pago |
| `PAGO_NO_COINCIDE` | El total cambió desde que se autorizó | Volver a pedir el intento y pagar otra vez |
| `PAGO_RECHAZADO` (402) | El banco rechazó el cobro | Ofrecer otra tarjeta o efectivo |
| `PAGOS_NO_CONFIGURADO` (503) | Stripe no está configurado | Ocultar la opción de tarjeta |

La lista completa está en el schema `Error` de `openapi.yaml`. Todos los valores numéricos (montos, distancias, tiempos) están en la sección de reglas de negocio de la Definición del proyecto.

### Sesión en las apps

- **Las 3 apps móviles entran con Firebase Authentication** (`POST /auth/firebase`, flujo completo en la sección 13). `POST /auth/login` con correo y contraseña de PaPedir queda para la web y para pruebas.
- Las dos rutas envían `app` (`cliente`, `tienda`, `repartidor` o `web`). El backend rechaza con 403 si el rol no corresponde a la app.
- `accessToken` dura 15 min y `refreshToken` 7 días.
- Los tokens se guardan con `flutter_secure_storage`, nunca en `SharedPreferences`.
- Un interceptor de `dio` en `core` agrega el token y maneja el refresh automáticamente.
- Después del login se registra el token de FCM con `PUT /usuarios/me/dispositivo`.
- El registro envía `aceptoTerminos: true` después de mostrar las ligas de `GET /legal`. Si `usuario.terminosPendientes` es `true`, la app pide aceptar los nuevos con `POST /usuarios/me/terminos`.
- Cuentas (las 3 apps): cerrar sesión en todos lados y eliminar cuenta (`DELETE /usuarios/me` con `{ idToken }`). Las tiendas de Apple y Google exigen poder eliminar la cuenta desde la app. Contraseña, verificación del correo y recuperación se hacen con el SDK de Firebase (sección 13); las rutas `/auth/verificar-correo` y `PUT /usuarios/me/password` son para cuentas de PaPedir (la web) y a las cuentas de Firebase les responden `CUENTA_FIREBASE`. `POST /auth/recuperar` sí sirve para todas: a una cuenta de Firebase con correo le manda por correo el enlace de Firebase para crear la contraseña nueva (sin código), y a una de Google o GitHub le explica con qué botón entrar.

### Sucursales (App Tienda)

- Un dueño puede tener varias sucursales: `GET /tiendas/mias`. Una sucursal nueva **se pide** con `POST /tiendas/solicitudes` y queda en revisión hasta que soporte o admin la aprueben (ver "Fase 4"). `POST /tiendas/mias` es un alias de la solicitud.
- Para trabajar con una sucursal, la app manda el header `X-Tienda-Id` en las rutas `/tiendas/mia...`, `GET /pedidos` y los pedidos manuales. Sin header se usa la primera sucursal, así que una app que no maneje sucursales sigue funcionando igual.
- Mostrar `abiertaAhora` (no `abierta`): considera el interruptor de la tienda, la pausa temporal (`/tiendas/mia/pausa`) y el horario semanal (`/tiendas/mia/horario`).
- Productos: varias fotos (`imagenes`), inventario (`stock`, `null` = sin control) y opciones (`PUT /productos/{id}/opciones`). Para mostrar "Agotado" usar `agotado`.

### Opciones en el carrito (App Cliente)

Cada producto del menú trae `grupos` (por ejemplo "Salsa: elige 1", "Extras: hasta 3"). En el carrito cada elemento manda `opciones: [ids]`; el mismo producto con opciones distintas va en elementos separados. Si una opción obligatoria falta, el backend responde 400 con el grupo en `message`. El pedido muestra `etaMin` (minutos aproximados de llegada) y, con repartidor, su `vehiculo`, `fotoUrl` y `calificacion`.

### Repartidor (App Repartidor)

Vehículo (`/repartidor/vehiculo`), documentos (`GET/POST /documentos`: INE y licencia obligatorias), ganancias y corte de efectivo del día (`/repartidor/ganancias`), y `etaMin` en cada parada del viaje.

### Fase 3: cliente y negocio

App Cliente (Omar):
- Carrito: `cupon` y `propina` en cotizar/crear; la cotización devuelve `descuento`, `recargos` (lluvia, nocturno, zona…) y el `total` final.
- Pedido programado: `programadoPara` (hora de entrega, de 45 min a 7 días). Nace en estado `programado` y pasa a `creado` solo.
- Carrito de 2 o 3 tiendas: `POST /pedidos/grupo` crea un pedido por tienda unidos por `grupoId`.
- `POST /pedidos/{id}/repetir`, favoritos (`/favoritos`), búsqueda de productos (`/productos/buscar`), reseñas (`/tiendas/{id}/resenas`).
- Cancelar con motivo del catálogo: `GET /catalogos/motivos-cancelacion` y mandar `{ codigo }`.

Las 3 apps:
- Bandeja de notificaciones: `GET /notificaciones` (con `noLeidas`), marcar leídas. Todo push también queda ahí.
- Chat del pedido entre cliente y repartidor: `GET/POST /pedidos/{id}/mensajes` mientras va en camino.

App Tienda: cupones propios (`/tiendas/mia/cupones`), responder reseñas (`POST /pedidos/{id}/calificacion/respuesta`), rechazar con `{ codigo }`, y su cartera (`GET /cartera`). El `montoAPagarTienda` ya descuenta sus cupones.

App Repartidor: `propina` en el pedido y el viaje, `gananciaNeta` en ganancias, su cartera (`GET /cartera`) y la ruta por calles del viaje (`GET /repartidor/viaje-actual/ruta`, dibujar sus `puntos` en vez de líneas rectas).

Dinero en efectivo: el repartidor cobra el `total`, paga `montoAPagarTienda` a la tienda y se queda con envío + propina. PaPedir lleva la cuenta en la **cartera** de cada uno (ver "Fase 4"). Admin registra los pagos en la web (liquidaciones).

### Fase 4: cartera, solicitudes y aprobación de cuentas

**Cartera (como DiDi), para las 3 apps:** `GET /cartera` (alias `/saldo`) devuelve `saldo`, `estado` (`a_favor`, `debe`, `en_cero`), `limiteDeuda`, `bloqueado` y los `movimientos` paginados.

- Signo: **positivo = dinero a favor; negativo = lo que debe a PaPedir.** Mostrar "Tienes $X a favor" o "Debes $X".
- Tienda: en efectivo debe la comisión; con tarjeta se le abona su venta; se le abona la tarifa cuando un cliente cancela tarde.
- Repartidor: debe la comisión del envío y el adeudo de clientes que cobró en efectivo; se le abona lo cobrado con tarjeta, los cupones de PaPedir y el saldo que usó el cliente en efectivo (cobró de menos).
- Cliente: suma por reembolsos de soporte; resta por cancelar tarde en efectivo. **Se aplica sola al pedir:** la cotización y el pedido traen `saldoAplicado` (saldo a favor que se descontó) y `deudaCobrada` (adeudo que se sumó). El `total` ya los incluye; la app solo los muestra como renglones del resumen. Si el pedido no se entrega, se devuelven solos.
- Con `bloqueado = true` la cuenta pasó su límite (admin lo fija en la web) y las acciones responden `DEUDA_EXCEDIDA`.

**Cancelación del cliente:** puede cancelar hasta antes de que un repartidor tome el pedido. Si el pedido es en efectivo y la tienda ya lo aceptó, cuesta la tarifa de cancelación (va a su cartera y se le abona a la tienda). Cada pedido trae `cancelacion: { permitida, cargo }` solo para el cliente: el botón se muestra con `permitida` y, si `cargo > 0`, la app avisa el monto antes de confirmar.

**Solicitud de cuenta (tienda y repartidor):** al registrarse quedan en `pendiente_aprobacion` (`CUENTA_PENDIENTE` al intentar trabajar). Soporte o admin la aprueban (`cuenta:aprobada`) o la regresan con motivo (`cuenta:rechazada`); el motivo viene en `motivoRechazo` de `GET /auth/me`. La app muestra la pantalla "Tu cuenta está en revisión" y, si hay `motivoRechazo`, qué debe corregir (por ejemplo, volver a subir un documento).

**Solicitudes de tienda (App Tienda):** un dueño ya aprobado pide otra tienda o sucursal con `POST /tiendas/solicitudes` (mismos campos que antes, más `imagenUrl` y `copiarMenuDe` opcionales). Ve el estado de las suyas con `GET /tiendas/solicitudes` (`pendiente`, `aprobada`, `rechazada` con `motivo`, `cancelada`) y puede cancelar una pendiente con `DELETE /tiendas/solicitudes/{id}`. Al aprobarse llega `solicitud_tienda:aprobada` con el `tiendaId`; la tienda nace cerrada y aparece en `GET /tiendas/mias`.

### Fase 5: ubicaciones y catálogos

**Capturar una ubicación (las 3 apps y la web):** siempre con el mismo patrón.
1. Campo de texto con sugerencias mientras se escribe: `GET /geo/sugerencias?q=...&lat=&lng=` (mínimo 3 letras, esperar ~300 ms entre teclas; mandar la posición del teléfono para priorizar lo cercano). Cada sugerencia trae `texto`, `detalle` y `ubicacion`.
2. Al elegir una, se mueve el marcador del mapa a esa `ubicacion` y el texto queda en el campo.
3. El usuario puede afinar arrastrando o tocando el mapa; con el punto nuevo se pide `GET /geo/direccion?lat=&lng=` para actualizar el texto (si `resultado` es `null`, se deja escribir a mano).
4. Si responde `GEO_NO_DISPONIBLE` (503), se oculta la lista y se pide marcar el punto en el mapa.
Aplica a direcciones del cliente, la tienda (registro, edición, solicitud de sucursal) y cualquier ubicación nueva. El backend usa Photon (OpenStreetMap); si después se cambia a Google Places, las apps no cambian.

**Catálogos:** `GET /catalogos` (público) trae las categorías de tienda, los motivos de cancelación, los documentos por rol y la versión de términos vigentes. Admin los edita en la web, así que las apps **no** deben tener esas listas fijas en el código: las leen de aquí (por ejemplo, el selector de categoría del registro de tienda y la lista de documentos del repartidor). `CategoriaTienda` y `TipoDocumento` ya no son enums cerrados en el contrato.

**Límites que las apps deben respetar en sus formularios (1.10.1):** teléfonos de 10 dígitos exactos (solo números, lada incluida); todo `motivo` hasta 500 caracteres; propina hasta $500 (crear y editar); precios con hasta 2 decimales (no limitar el campo a pasos de 0.5); nombre de categoría de menú hasta 40; búsquedas (`q`) hasta 60. Validar en el formulario evita que el usuario se entere hasta que el backend responde 400.

**Campos que pueden venir en `null` (1.10.2):** los teléfonos de un pedido (`tienda.telefono`, `destino.telefono`, `repartidor.telefono`) se ocultan cuando el pedido terminó o quien consulta no debe verlos, y `Tienda.telefono` puede faltar en sucursales. En los modelos de las apps van como `String?`; si el botón de llamar no tiene número, se ofrece el chat o soporte. Regla general: todo campo `nullable: true` del contrato se declara opcional en el modelo, y el `catch` que rodea a una petición atrapa cualquier error (no solo `DioException`), porque un fallo al leer el JSON deja la pantalla cargando sin avisar.

**Historial del repartidor:** `GET /repartidor/historial` trae `resumen` (`entregas`, `propinas`, `gananciaNeta`) de toda su vida en la app; el encabezado usa eso y no la suma de la página cargada.

### Cancelaciones: reembolsos, compensaciones y resolución (1.11.0)

**Automático al cancelar o rechazar (cualquier actor):**
- Tarjeta: se reembolsa el total a la tarjeta (o a la cartera si soporte lo elige). Si Stripe falla, el pedido queda `reembolso_fallido` y soporte lo reintenta (`POST /soporte/pedidos/{id}/reembolso/reintentar { destino: tarjeta | cartera }`).
- El saldo de cartera que el cliente usó se le devuelve.
- Si el repartidor **ya llevaba el pedido** (`en_camino` o `en_domicilio`), se le abona solo su envío y, en efectivo, lo que le pagó a la tienda (movimiento `compensacion_repartidor`). El repartidor nunca pierde dinero por una cancelación; PaPedir lo pone y después se le cobra a quien tuvo la culpa.

**Resolver la cancelación (soporte o admin, una vez por pedido):** `GET /soporte/pedidos/{id}/resolucion` trae las compensaciones sugeridas para cada posible culpable (cliente, tienda, repartidor o PaPedir). Soporte elige la culpa, edita o quita sugerencias, agrega lo que acuerde con la persona y lo aplica con `POST`. Cada acción es un movimiento `resolucion` en la cartera. La culpa suma al contador `cancelacionesAtribuidas` de la cuenta.

**Ajustes manuales:** soporte también abona o carga a mano (`POST /soporte/usuarios/{id}/ajuste`) hasta `cartera.ajusteMaxSoporte` por movimiento (por omisión $500); admin no tiene tope. Las sanciones (pausar tienda, banear cuenta) ya las puede hacer soporte.

**Apps:** la cartera puede mostrar los tipos nuevos `compensacion_repartidor` y `resolucion` con su `descripcion`; no hay que cambiar nada más. El repartidor recibe la notificación "Pedido cancelado: no pierdes".

**Vehículo del repartidor (1.11.1):** lo registra él mismo al darse de alta (en revisión, o la primera vez si un admin lo creó ya aprobado). En bicicleta no lleva placa. Ya aprobado y con vehículo, `PUT /repartidor/vehiculo` responde 409 `VEHICULO_BLOQUEADO` y la app lo muestra de solo lectura con "abre un ticket con soporte"; soporte lo cambia desde el panel. Sin vehículo no puede conectarse (409 `SIN_VEHICULO`): la app debe llevarlo a registrarlo.

**Cupones visibles y código en pedidos manuales (1.12.0):**
- `GET /tiendas/{id}/cupones` devuelve los cupones que el cliente puede usar en esa tienda: los activos de la tienda y los de PaPedir (`deLaTienda = false`), dentro de su vigencia y sin agotar. Es solo para mostrarlos (tarjetas en el menú, chips en el checkout); `POST /pedidos/cotizar` sigue validando todo (compra mínima, usos por cliente, primer pedido).
- Los pedidos manuales ahora llevan `codigoEntrega`. Lo ve la tienda que lo capturó (en la respuesta de `POST /pedidos/manual` y en el detalle) para compartirlo por WhatsApp o llamada con quien recibe; el repartidor lo pide al entregar igual que en los pedidos de la app. Los pedidos manuales creados antes de este cambio no tienen código y se entregan sin él.

**Ficha de cuenta de tienda (1.12.1):** `GET /soporte/usuarios/{id}` regresa por cada tienda también `categoria`, `telefono`, `direccion` y `ubicacion`, para que soporte vea dónde está el negocio antes de aprobarlo.

### Estados del pedido

```
creado → aceptado_tienda → listo_para_recoger → asignado → en_tienda → en_camino → en_domicilio → entregado
   │            │                  │
   └→ rechazado └──── cancelado ───┘   (después de "asignado" solo soporte cancela; ver tarifa en "Fase 4")
```

Los pedidos manuales de la tienda nacen directamente en `listo_para_recoger`. Si la tienda no responde en 5 minutos, el backend cancela el pedido solo.

| Acción | Quién | Endpoint |
|---|---|---|
| Cotizar | Cliente · Tienda (manual) | `POST /pedidos/cotizar` · `/pedidos/cotizar-manual` |
| Aceptar / rechazar | Tienda | `POST /pedidos/{id}/aceptar` · `/rechazar` |
| Marcar listo | Tienda | `POST /pedidos/{id}/listo` |
| Cancelar | Cliente y tienda (antes de `asignado`; el cliente paga tarifa si es efectivo y la tienda ya aceptó) | `POST /pedidos/{id}/cancelar` |
| Tomar (máx. 4 por viaje) | Repartidor | `POST /repartidor/pedidos/{id}/tomar` |
| Llegada / salida tienda (geocerca 150 m) | Repartidor | `POST /repartidor/pedidos/{id}/llegada-tienda` · `/salida-tienda` |
| Llegada / entrega con código (geocerca 150 m) | Repartidor | `POST /repartidor/pedidos/{id}/llegada-cliente` · `/entregado` (todas mandan `{ "ubicacion": { "lat", "lng" } }`; la entrega además `codigoEntrega`) |
| Ruta por calles del viaje | Repartidor | `GET /repartidor/viaje-actual/ruta` |
| Calificar (hasta 24 h después) | Cliente | `POST /pedidos/{id}/calificar` |
| Cancelar (reembolso a tarjeta o cartera, con o sin cargo), completar, corregir ubicación, liberar, reembolsar a la cartera | Soporte | `/soporte/pedidos/{id}/...` |

---

## 5. Tiempo real (Socket.IO)

OpenAPI no describe WebSockets, así que este es el contrato de eventos.

**Conexión:** misma URL base de la API (sin `/api/v1`), namespace `/realtime`, enviando el token en el handshake:

```dart
final socket = io('$baseUrl/realtime', OptionBuilder()
    .setTransports(['websocket'])
    .setAuth({'token': accessToken})
    .build());
```

Al conectarse, el backend une al usuario automáticamente a sus salas: `usuario:{id}`, `tienda:{tiendaId}`, `repartidores` o `soporte` según el rol. Con un token inválido el servidor emite `error` y desconecta.

Los eventos que emiten las apps responden con un *ack*: `{ ok: true }` o `{ ok: false, error }` (en Dart: `socket.emitWithAck(...)`).

### Eventos que emite el servidor

| Evento | Lo recibe | Payload |
|---|---|---|
| `pedido:nuevo` | Tienda y soporte | `Pedido` (sin `codigoEntrega`) |
| `pedido:actualizado` | Cliente, tienda y repartidor del pedido; soporte | `{ pedidoId, estado, actualizadoEn }` |
| `pedido:disponible` | Todos los repartidores con socket abierto | `PedidoDisponible` con `distanciaATiendaKm: null`. Es solo un aviso: la app vuelve a pedir `GET /repartidor/pedidos-disponibles`, que aplica radio y encadenamiento |
| `pedido:tomado` | Repartidores (para quitarlo del mapa; también al cancelarse) | `{ pedidoId }` |
| `repartidor:ubicacion` | Cliente y tienda del pedido en curso | `{ pedidoId, lat, lng, actualizadoEn }` |
| `pedido:sin_repartidor` | Soporte (web) | `{ pedidoId, folio }` → lleva 15 min listo sin repartidor |
| `ticket:nuevo` | Soporte (web) | `Ticket` |
| `ticket:mensaje` | Participantes del ticket | `Mensaje` |
| `ticket:actualizado` | Creador del ticket | `{ ticketId, estado }` |
| `cuenta:baneada` | El usuario baneado | `{ motivo }` → la app cierra sesión |
| `cuenta:aprobada` | Tienda o repartidor aprobado | `{}` → la app quita el aviso de cuenta en revisión |
| `cuenta:rechazada` | Tienda o repartidor cuya solicitud regresó soporte | `{ motivo }` → mostrar qué debe corregir |
| `solicitud_tienda:aprobada` | El dueño | `{ solicitudId, tiendaId }` → recargar `GET /tiendas/mias` |
| `solicitud_tienda:rechazada` | El dueño | `{ solicitudId, motivo }` |
| `solicitud_tienda:nueva` | Soporte (web) | `{ solicitudId, nombre, dueno }` |
| `tienda:actualizada` | Sala de la tienda | `{ tiendaId, eliminada? }` → admin editó o dio de baja la tienda; recargar `GET /tiendas/mia` |
| `mapa:repartidor` | Soporte (web) | `{ repartidorId, lat, lng, actualizadoEn }` → mapa en vivo |
| `notificacion:nueva` | El usuario | `{ id, titulo, cuerpo, datos, creadoEn }` → sumar 1 al globito de la campana |
| `pedido:mensaje` | Cliente y repartidor del pedido | `MensajePedido` (chat del pedido) |

### Eventos que emiten las apps

| Evento | Quién | Payload | Notas |
|---|---|---|---|
| `repartidor:ubicacion` | App Repartidor | `{ lat, lng }` | Cada 10 s mientras esté disponible o con viaje activo. Si el socket está caído, usar `PUT /repartidor/ubicacion` |
| `pedido:seguir` / `pedido:dejar` | Cliente, tienda | `{ pedidoId }` | Para recibir la ubicación del repartidor en la pantalla de seguimiento |
| `ticket:unirse` / `ticket:salir` | Todos | `{ ticketId }` | Al abrir y cerrar el chat |

**Regla:** el socket solo avisa. Ante un evento, la app vuelve a pedir el recurso por REST si necesita el detalle completo. Si el socket se desconecta, la app sigue funcionando refrescando cada 15 s.

---

## 6. Flutter: workspace y paquete `core`

`packages/core` lo mantiene **Dennis**. Las 3 apps dependen de él; nadie duplica código que debería estar ahí.

| Carpeta de `core` | Contenido |
|---|---|
| `api/` | Cliente `dio`, interceptor de JWT y refresh, manejo del formato de error |
| `models/` | `Usuario`, `Tienda`, `CategoriaProducto`, `Producto`, `Cotizacion`, `Pedido`, `Viaje`, `Ticket`, `Mensaje`, enums de estado |
| `auth/` | Pantallas de login y registro reutilizables, almacenamiento seguro de tokens |
| `realtime/` | Conexión Socket.IO y streams de eventos |
| `soporte/` | Lista de tickets, crear ticket y chat (se usa en las 3 apps) |
| `push/` | Inicialización de FCM y registro del dispositivo |
| `theme/` | Tema azul y blanco de PaPedir (colores, Inter, formas; código en la Definición del proyecto) y widgets comunes |

Acuerdos:

- Cambios en `core` van en su propio PR y requieren la aprobación de Omar, porque afectan sus apps.
- Si Omar necesita algo en `core` y Dennis está ocupado, Omar puede hacer el PR y Dennis lo revisa.
- Gestión de estado: **Riverpod** en las 3 apps. **Prohibido `setState` y `ValueNotifier`** (lo pide la materia): todo estado, aunque sea de un solo widget, va en un provider (`NotifierProvider`, `StateProvider`, `StreamProvider`...). HTTP: **dio**. Modelos: `json_serializable`.
- Cada app tiene su `applicationId`, nombre e ícono propios para poder instalarse las 3 en el mismo celular.

Estructura recomendada dentro de cada app:

```
lib/
├── main.dart
├── router.dart        (go_router)
├── features/
│   └── <funcionalidad>/   data/ · providers/ · screens/ · widgets/
└── config.dart        (lee API_URL)
```

---

## 7. Responsabilidades y entregables

### Victor — Backend + Web Admin/Soporte

| Entregable | Semana |
|---|---|
| Repo, NestJS base, conexión a Supabase, deploy en Render con `/api/v1/health` | 1 |
| Contrato `openapi.yaml` publicado y usuarios de prueba | 1 |
| Auth (registro, login por app, refresh, roles, aprobación, baneo) | 2 |
| Direcciones, tiendas, categorías, productos, uploads, cotización, pedidos y máquina de estados | 3 |
| Repartidor: pedidos cercanos con PostGIS, tomar pedido atómico, viajes de hasta 4, geocerca, código de entrega | 4 |
| Tickets, chat, soporte, admin, Socket.IO, FCM, auto-cancelación de 5 min, calificaciones | 5 |
| Web: login, bandeja de tickets con chat, búsqueda y acciones sobre pedidos | 6–9 |
| Web: aprobación de cuentas, baneos, dashboard de métricas | 10–12 |
| Swagger en producción, pruebas de integración, manual técnico | 13–18 |

### Omar — App Cliente + App Tienda

| Entregable | Semana |
|---|---|
| Wireframes de cliente y tienda | 1 |
| **Cliente:** registro/login, mis direcciones con selección en mapa | 2–3 |
| **Cliente:** tiendas cercanas, menú por categorías y carrito | 4–5 |
| **Cliente:** cotización, confirmar pedido, mis pedidos, línea de tiempo con `eventos` | 6–7 |
| **Cliente:** seguimiento en vivo, código de entrega, cancelar, calificar | 8 |
| **Tienda:** registro (cuenta en revisión), abrir/cerrar, categorías y productos con foto | 9–10 |
| **Tienda:** bandeja en tiempo real con contador de 5 min, aceptar/rechazar/listo | 11–12 |
| **Tienda:** pedido manual con captura de dirección en mapa | 13 |
| Soporte integrado (desde `core`), push, pruebas y APKs de cliente y tienda | 14–16 |
| Manual de usuario de cliente y tienda | 17–18 |

### Dennis — App Repartidor + `core`

| Entregable | Semana |
|---|---|
| Wireframes del repartidor, workspace de Dart y esqueleto de `core` | 1 |
| `core`: cliente API, modelos, auth, almacenamiento de tokens, theme | 2–3 |
| `core`: realtime, push y módulo de soporte (tickets y chat) | 4–5 |
| **Repartidor:** login, conectarse/desconectarse, permisos de ubicación | 6 |
| **Repartidor:** mapa con pedidos disponibles en tiempo real, tomar pedido | 7–8 |
| **Repartidor:** viaje actual con paradas y trazado de ruta | 9–10 |
| **Repartidor:** marcas con geocerca, entrega con código, efectivo a pagar y cobrar, llamar | 11–12 |
| **Repartidor:** ubicación en segundo plano, encadenar pedidos cercanos, historial | 13–14 |
| Pruebas en dispositivo real y APK del repartidor | 15–16 |
| Manual de usuario del repartidor | 17–18 |

### Todos

- Semana 1: revisar y aprobar el contrato.
- Desde la semana 5: probar contra el backend real los flujos entre apps y el tiempo real.
- Semana 14: todo apunta al backend real; el mock queda solo para pruebas aisladas.
- Semanas 17–18: prueba completa de punta a punta y ensayo de la demo.

---

## 8. Usuarios de prueba (seed)

El backend crea estos usuarios en desarrollo. Contraseña para todos: `PaPedir123!`

| Email | Rol | Se usa en |
|---|---|---|
| `cliente@papedir.test` | cliente | App Cliente |
| `tienda@papedir.test` | tienda (Tacos Don Pepe) | App Tienda |
| `repartidor@papedir.test` | repartidor | App Repartidor |
| `soporte@papedir.test` | soporte | Web |
| `admin@papedir.test` | admin | Web |
| `tienda.pendiente@papedir.test` | tienda sin aprobar | App Tienda (probar pantalla de cuenta en revisión) |

El seed también crea 4 tiendas aprobadas en Celaya con categorías y productos, y 6 pedidos en `listo_para_recoger` para que el repartidor pueda probar su mapa y encadenar pedidos sin depender de la App Tienda.

Estas credenciales son solo para desarrollo y nunca se usan en producción con datos reales.

---

## 9. Git y forma de trabajo

### Ramas en `papedir-backend`

```
main              producción: Render despliega en cada merge. Protegida.
└── develop       integración. Protegida.
    └── feature/<tema>    ej. feature/api-pedidos, fix/refresh-token
```

### Ramas en `papedir-frontend`

Cada app y la web tienen su propia rama de integración, para que cada quien trabaje aislado y todo se junte solo en `develop`:

```
main                      producción: Vercel despliega web/, se generan los APK
└── develop               integración de todo el front
    ├── dev-core          paquete core            (Dennis)
    │   └── core/<tema>         ej. core/auth, core/realtime
    ├── dev-cliente       App Cliente             (Omar)
    │   └── cliente/<tema>      ej. cliente/carrito
    ├── dev-tienda        App Tienda              (Omar)
    │   └── tienda/<tema>       ej. tienda/catalogo
    ├── dev-repartidor    App Repartidor          (Dennis)
    │   └── repartidor/<tema>   ej. repartidor/mapa
    └── dev-admin         Web Admin/Soporte       (Victor)
        └── admin/<tema>        ej. admin/tickets
```

Las ramas de área se llaman `dev-<área>` y las de tarea `<área>/<tema>`; Git no permite tener a la vez una rama `cliente` y otra `cliente/carrito`, por eso los nombres son distintos.

Flujo:

```bash
# 1. empezar una tarea desde la rama de su área
git checkout dev-cliente && git pull
git checkout -b cliente/carrito

# 2. al terminar: PR de cliente/carrito → dev-cliente

# 3. traer a su área los cambios de core que ya están en develop
git checkout dev-cliente && git pull
git merge origin/develop
```

- Al cerrar cada sprint (cada 2 semanas): PR de cada `dev-<área>` → `develop`, revisado por los otros dos.
- `core` entra primero a `develop` (vía `dev-core`); después cada área hace `git merge origin/develop`.
- En cada hito: `develop` → `main`, con los tres de acuerdo.
- Cada rama de área solo modifica su carpeta. Un `CODEOWNERS` pide la revisión del dueño:

```
# .github/CODEOWNERS
/apps/cliente/       @omar
/apps/tienda/        @omar
/apps/repartidor/    @dennis
/packages/core/      @dennis @omar
/web/                @Victorml55
/docs/openapi.yaml   @Victorml55
```

(Sustituyan `@omar` y `@dennis` por sus usuarios de GitHub.)

### Commits

[Conventional Commits](https://www.conventionalcommits.org/es/), en español:

```
feat(cliente): agregar pantalla de carrito
fix(core): renovar token al recibir 401
docs: sincronizar contrato
refactor(api): mover cálculo de envío a un servicio
```

### Pull Requests

- Todo entra por PR; nadie hace push directo a `main`, `develop` ni a las ramas `dev-*`.
- Cada PR necesita **1 aprobación** de otro integrante (2 si toca `core` o el contrato).
- El PR describe qué cambia y cómo probarlo, con capturas si es pantalla.
- Se hace merge a `main` al cerrar cada hito, con los tres de acuerdo.
- Nunca se suben `.env`, llaves ni el `google-services.json` de producción. Cada repo tiene su `.env.example`.

### Calidad

- Backend: ESLint + Prettier; `npm run lint` y `npm test` deben pasar.
- Flutter: `dart format .` y `flutter analyze` sin errores.
- GitHub Actions corre lint y pruebas en cada PR.

---

## 10. Definición de "terminado"

Una tarea está terminada cuando:

- [ ] Funciona contra el mock **y** contra el backend real (cuando ya exista).
- [ ] Maneja estados de carga, vacío y error.
- [ ] Respeta el contrato y las convenciones de este documento.
- [ ] Pasa lint/analyze y tiene sus pruebas básicas.
- [ ] Fue revisada y aprobada en un PR.
- [ ] Está marcada como hecha en el tablero.

---

## 11. Comunicación

- **Tablero:** GitHub Projects con columnas *Por hacer · En progreso · En revisión · Hecho*. Cada tarea es un issue con responsable y semana.
- **Reuniones:** dos por semana, de 15 minutos: qué hice, qué haré, qué me bloquea.
- **Bloqueos:** si alguien está bloqueado más de un día, lo avisa en el grupo. Si es por el backend, se sigue trabajando con el mock.
- **Retrasos:** si un entregable va a llegar tarde, se avisa antes de la fecha, no después.
- **Desacuerdos técnicos:** se discuten en el issue; si no hay consenso, se decide por mayoría.

---

## 12. Aceptación

| Integrante | Acepto estos acuerdos | Fecha |
|---|---|---|
| Mendoza Lara Victor Manuel | ☐ | |
| Mandujano Ávila Omar | ☐ | |
| Quintana Lazgare Dennis Adrián | ☐ | |

---

## 13. Requisitos de la parte móvil (Desarrollo de Aplicaciones Móviles)

La guía de la materia pide Firebase (Auth, Database, Storage y Cloud Messaging), pagos, sensores y otros puntos de UI. Así se cumplen sin cambiar la arquitectura: Supabase sigue siendo la base del negocio.

### Quién hace qué

Las piezas compartidas van en `core` (Dennis) para no hacerlas 3 veces. Cada quien hace commits de lo suyo: la materia evalúa la autoría en GitHub.

| Requisito | Victor (backend y Firebase) | Dennis (`core` + Repartidor) | Omar (Cliente + Tienda) |
|---|---|---|---|
| Firebase Authentication | `POST /auth/firebase` ✅. Activar Google, GitHub y correo en la consola | Login con Google, GitHub y correo; verificar correo, reenviar y recuperar contraseña; pantalla "Completa tu registro" | Usar el login de `core`; en Tienda, los datos de la tienda en el registro |
| Perfil y foto | Foto del proveedor y regla `puedeCambiarFoto` ✅ | Pantalla de perfil en `core`: avatar del proveedor; subir foto a Firebase Storage solo si `puedeCambiarFoto` | Mostrar el avatar en el dashboard de Cliente y Tienda |
| Firebase Database | Crear Firestore y pegar las reglas | Repositorio de preferencias en `core` con un `StreamProvider` en tiempo real | Pantalla de ajustes en sus apps (tema, fuente, notificaciones) |
| Firebase Storage | Crear Storage y pegar las reglas | Subida del avatar en `core` | — |
| Cloud Messaging | Crear los temas y enviar desde la consola | Listener global y los 3 estados (primer plano, segundo plano, cerrada); suscribirse a temas según las preferencias | Elegir a qué temas se suscribe cada app |
| Estado sin `setState` | — | Riverpod en `core` y Repartidor | Riverpod en Cliente y Tienda |
| Fuentes y tema claro/oscuro | — | `theme/` con `google_fonts` y `ThemeMode` leído de las preferencias | Usarlo |
| Onboarding | — | Widget de onboarding reutilizable en `core` | Pantallas de onboarding de Cliente y Tienda |
| Responsivo (móvil y escritorio) | — | Repartidor con `LayoutBuilder` | Cliente y Tienda con `LayoutBuilder` (menú lateral en escritorio) |
| Widget avanzado | — | `DraggableScrollableSheet` sobre el mapa del repartidor | Cliente: `Hero` + `SliverAppBar` en el menú; Tienda: `Slidable` en productos |
| Caché de imágenes sin conexión | — | `cached_network_image` en los widgets comunes | Usarlo en menú y productos |
| Sensor | — | Huella (`local_auth`) para confirmar la entrega | Cliente: huella para confirmar el pago. Tienda: agitar el celular (`sensors_plus`) para pausar pedidos |
| Mapa nativo (sin WebView) | — | `google_maps_flutter`: pedidos disponibles y ruta del viaje | Cliente: tienda y repartidor en vivo. Tienda: su ubicación |
| Pagos | Stripe en modo prueba: pago de pedidos y planes de tienda ✅ | — | Cliente: pago con tarjeta (`flutter_stripe`). Tienda: pantalla de planes |
| Reporte técnico | Arquitectura, backend y la justificación de la sección "Por qué Firebase y Supabase" | Su app y `core` | Sus apps |

### Orden

1. **Victor:** activa Firebase (Auth, Firestore y Storage) y pega las reglas de abajo. ✅ `POST /auth/firebase` ya está.
2. **Dennis:** login con Firebase, preferencias y push en `core`. Omar y él lo usan en cuanto esté.
3. **Omar y Dennis:** onboarding, mapa, sensor, widget avanzado y responsivo. No dependen del backend.
4. **Victor:** pagos con Stripe ✅. **Omar:** pantallas de pago y planes (flujo abajo).

### Pago con tarjeta (App Cliente)

```dart
// main(): Stripe.publishableKey = (await api.get('/pagos/config')).data['publishableKey'];
// 1. Pedir el intento con el mismo cuerpo de /pedidos/cotizar
final r = (await api.post('/pagos/intento', data: carrito)).data;
// 2. Formulario nativo de tarjeta (CardField o PaymentSheet de flutter_stripe) y confirmar
await Stripe.instance.initPaymentSheet(paymentSheetParameters: SetupPaymentSheetParameters(
  paymentIntentClientSecret: r['clientSecret'], merchantDisplayName: 'PaPedir'));
await Stripe.instance.presentPaymentSheet();     // aquí va la confirmación con huella (sensor)
// 3. Crear el pedido: el backend verifica el monto y cobra
await api.post('/pedidos', data: {...carrito, 'metodoPago': 'tarjeta', 'paymentIntentId': r['paymentIntentId']});
```

- Tarjeta de prueba: `4242 4242 4242 4242`, cualquier fecha futura y CVC. Fondos insuficientes: `4000 0000 0000 9995`.
- Si el pedido se cancela o rechaza, el backend reembolsa solo (`pagoEstado: reembolsado`).
- Con tarjeta, `montoAPagarTienda` y `totalACobrar` son 0: el repartidor no maneja efectivo en ese pedido.
- Los carritos de varias tiendas (`/pedidos/grupo`) son solo en efectivo.

### Planes de tienda (App Tienda)

- `GET /planes`: Básico (gratis, comisión general), Pro ($199/mes, 7 %) y Premium ($399/mes, 4 % y primero en búsquedas).
- `POST /tiendas/mia/plan { plan }` → si cuesta, devuelve `clientSecret`; se paga con PaymentSheet y luego `POST /tiendas/mia/plan/confirmar { paymentIntentId }`.
- `GET /tiendas/mia/plan`: plan vigente, vencimiento, comisión que se aplica y pagos. Cada pago da 30 días; al vencer vuelve a Básico y llega una notificación.

### Dinero con tarjeta

PaPedir cobra el total. Al entregarse, la tienda recibe a su favor su venta (`venta_tarjeta`) menos su comisión, y el repartidor su envío y propina (`envio_tarjeta`) menos la comisión del envío; se salda en las liquidaciones de admin como el resto.

### Login con Firebase: flujo en la app

```dart
// 1. Iniciar sesión con Firebase (Google, GitHub o correo)
final cred = await FirebaseAuth.instance.signInWithProvider(GoogleAuthProvider()); // o GithubAuthProvider(), o signInWithEmailAndPassword
// 2. Cuentas de correo: si no ha verificado, no dejar pasar
if (cred.user!.providerData.first.providerId == 'password' && !cred.user!.emailVerified) {
  await cred.user!.sendEmailVerification();   // botón "Reenviar" = llamar esto otra vez
  // mostrar "Revisa tu correo"; al volver: await user.reload()
}
// 3. Cambiar el token de Firebase por la sesión de PaPedir
final idToken = await cred.user!.getIdToken();
final r = await api.post('/auth/firebase', data: {'idToken': idToken, 'app': 'cliente'});
// 404 REGISTRO_REQUERIDO → pantalla "Completa tu registro" y repetir con:
//   {'idToken': ..., 'app': 'cliente', 'registro': {'telefono': '4611234567', 'aceptoTerminos': true}}
// 200 → guardar accessToken y refreshToken como siempre
```

- Registro con correo: `createUserWithEmailAndPassword` + `sendEmailVerification()`.
- Recuperar contraseña: `FirebaseAuth.instance.sendPasswordResetEmail(email: ...)`.
- Eliminar cuenta: `DELETE /usuarios/me` con `{ "idToken": <token reciente> }`; el backend también la borra de Firebase.
- Cerrar sesión: `POST /auth/logout` y `FirebaseAuth.instance.signOut()`.

### Firestore: preferencias del usuario

Un documento por usuario de Firebase (`uid`):

```
usuarios/{uid}
  tema: "sistema" | "claro" | "oscuro"
  fuente: "normal" | "grande"
  onboardingVisto: true
  temasFCM: ["promociones", "novedades"]
  notificaciones: { pedidos: true, promociones: false, chat: true }
  busquedasRecientes: ["tacos", "farmacia"]     // solo Cliente, máximo 10
```

- Se escucha con `snapshots()` en un `StreamProvider`: si cambia en un dispositivo, se ve en el otro al instante (sirve para la demo).
- Firestore guarda una copia en el dispositivo, así que el tema y el onboarding funcionan sin internet y antes de iniciar sesión (con el último usuario).
- Aquí **nunca** van datos del negocio (pedidos, direcciones, carrito, dinero).

### Firebase Storage: foto de perfil

- Ruta: `avatares/{uid}.jpg`. Solo si `usuario.puedeCambiarFoto` es `true` (cuentas de correo).
- Después de subirla: `PATCH /usuarios/me` con `{ "fotoUrl": await ref.getDownloadURL() }`.
- Las fotos de productos, tiendas, evidencias y documentos siguen yendo por `POST /uploads` y `POST /documentos`.

### Cloud Messaging: temas

| Tema | Quién se suscribe | Para qué (se envía desde la consola de Firebase) |
|---|---|---|
| `novedades` | Todas las apps | Avisos generales de PaPedir |
| `promociones` | Cliente, si lo activa en ajustes | Cupones y promociones |
| `tiendas` | App Tienda | Avisos para tiendas |
| `repartidores` | App Repartidor | Avisos para repartidores (lluvia, alta demanda) |

- Listener global en la raíz de la app: `FirebaseMessaging.onMessage` (primer plano, mostrar con `flutter_local_notifications`), `onMessageOpenedApp` (segundo plano) y `getInitialMessage()` (app cerrada). Más `onBackgroundMessage` como función de nivel superior.
- Los avisos de pedidos que manda el backend (aceptado, en camino...) siguen llegando por token de dispositivo; se manejan con el mismo listener y abren la pantalla del pedido con `data.pedidoId`.

### Por qué Firebase y Supabase (para el reporte)

Los datos del negocio (pedidos, tiendas, productos, dinero) necesitan transacciones, relaciones, reglas validadas en el servidor y consultas geográficas: viven en PostgreSQL (Supabase) y solo se tocan por la API. Las preferencias son un documento pequeño por usuario, sin relaciones, que se lee al arrancar la app, debe sincronizarse en tiempo real entre dispositivos y funcionar sin conexión: Firestore lo resuelve con su SDK y con reglas por usuario ligadas a Firebase Auth, sin cargar la API. Ningún dato se duplica entre las dos bases.
