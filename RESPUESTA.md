# CSRF en una SPA React (Vite) + API ASP.NET Core

**Escenario:** `app.bitsion.example` (SPA React) consume `api.bitsion.example` (API .NET). La sesión vive en una cookie. `PaymentForm.jsx` hace `POST /api/payments` con `credentials: 'include'`.

Explicación para un equipo que nunca vio CSRF.

---

## Idea en una frase

**CSRF (Cross-Site Request Forgery)** = el navegador de la víctima adjunta *solo* la cookie de sesión a cualquier petición dirigida a `api.bitsion.example`, **incluso si la petición la originó un sitio del atacante**. Si la API confía en "tiene cookie = es el usuario", el atacante hace que la víctima ejecute acciones sin saberlo.

El atacante **no roba la cookie ni la lee**. La *usa a ciegas* montándose en la sesión ya abierta.

---

## 1. Flujo del ataque (diagrama de secuencia)

El diagrama Mermaid completo está en [`flujo-csrf.mmd`](./flujo-csrf.mmd). Resumen de qué cookies viajan:

| # | Mensaje | ¿Viaja `.Bitsion.Session`? | Por qué |
|---|---------|:---:|---------|
| Login → API | `POST /api/login` | No | Todavía no existe la cookie |
| API → Víctima | `Set-Cookie` | — | Se **crea** la cookie (Secure, HttpOnly, **sin SameSite**) |
| Pago legítimo (SPA) | `POST /api/payments` desde `app.*` | Sí | El destino es `api.*`, la cookie le corresponde |
| Víctima visita sitio atacante | `GET /premio` | No | Otro host; esa cookie no es de `premios-gratis.example` |
| **Pago falsificado** | `POST /api/payments` desde el sitio atacante | **Sí** | **El navegador adjunta la cookie según el destino, no según el origen** |
| Token anti-CSRF | — | No existe | La app no lo implementa |
| Preflight CORS | — | No ocurre | Es una *petición simple* (ver punto 5) |

**Clave:** el navegador decide mandar la cookie mirando **a dónde va** la petición (`api.bitsion.example`), **no desde dónde sale**. Ese es el corazón de CSRF.

---

## 2. El HTML del sitio atacante

Está en [`atacante/index.html`](./atacante/index.html) (defangado: el auto-submit está comentado). Preguntas del enunciado:

**¿Por qué la víctima no ve nada raro?**
- La página muestra un **señuelo** ("validando tu premio").
- El `<form>` y el `<iframe>` son invisibles (`visibility:hidden`, 0×0).
- El `target="sumidero"` hace que la navegación del POST ocurra **dentro del iframe**, no en la pestaña: la URL de la víctima nunca cambia.
- El envío es **automático** (`form.submit()`), sin un clic.

**¿Por qué la API cree que la petición es legítima?**
- Llega con una **cookie de sesión válida** que el navegador adjuntó solo.
- La API solo valida "¿hay cookie?" → sí → asume que es el usuario.
- No hay token secreto por-petición que distinga "esto lo pidió mi SPA" de "esto lo pidió un tercero".

**¿Qué corre en el navegador y qué en el servidor?**
- **En el navegador de la víctima:** se ejecuta el HTML/JS del atacante (arma el POST, adjunta la cookie, envía). Toda la *falsificación* es client-side.
- **En el servidor (API):** se ejecuta la *acción con efecto*: valida la cookie y **debita el dinero**. El atacante no toca el servidor; lo acciona *a través del* navegador de la víctima.

> El servidor del atacante solo **sirve el HTML**. No ve la cookie ni la respuesta de la API (Same-Origin Policy se lo impide). No lo necesita: el daño se consuma en la API.

---

## 3. "Usamos React, que escapa todo" — refutación

**¿React previene CSRF? No.**

React/JSX protege contra **XSS**: cuando interpolás `{valor}` en JSX, React lo **escapa** para que no se interprete como HTML/JS. Eso evita que *texto del atacante se ejecute como código dentro de tu página*.

Pero CSRF **no inyecta nada en tu página**. El ataque vive en **otro sitio** (`premios-gratis.example`) con su **propio HTML**, que React ni ve ni controla. React corre en `app.bitsion.example`; el atacante ni siquiera carga la SPA — habla **directo con la API**.

Son dos ejes distintos:

| | XSS | CSRF |
|---|---|---|
| Qué explota | Tu página ejecuta código del atacante | El navegador adjunta la cookie a una petición de otro origen |
| Dónde vive el payload | Dentro de tu app | En el sitio del atacante |
| Qué lo mitiga | Escape de salida (JSX), CSP | Token anti-CSRF, SameSite, validar Origin |
| ¿El escape de JSX ayuda? | Sí | **No, es irrelevante** |

El escape de JSX y la defensa CSRF resuelven problemas que no se cruzan. Confiar en uno para el otro es un error de categoría.

---

## 4. `credentials: 'include'` y las variantes de token

```js
await fetch('https://api.bitsion.example/api/payments', {
  method: 'POST',
  credentials: 'include',   // <-- clave
  ...
});
```

**¿Qué hace `credentials: 'include'`?** Le dice a `fetch` que **adjunte las cookies** (y cabeceras de auth) aun en peticiones **cross-origin** (`app.*` → `api.*`). Sin él, `fetch` cross-origin **no manda cookies**.

**¿Por qué es pieza clave del problema?** Porque la app **decidió autenticarse con cookies cross-origin**. Esa misma mecánica — "el navegador manda la cookie según el destino" — es la que el atacante aprovecha. La SPA necesita `include` para funcionar; el atacante se beneficia del **mismo** envío automático. La cookie es *ambient authority*: viaja sola, la pida quien la pida.

### Comparación según dónde vive la credencial

| Esquema | ¿Vulnerable a CSRF? | ¿Vulnerable a XSS? | Por qué |
|---|:---:|:---:|---|
| **Cookie de sesión** (el caso actual) | **Sí** | Expuesta a acciones vía XSS | El navegador la adjunta **automáticamente** a `api.*`. El atacante no necesita leerla. |
| **JWT en memoria** (variable JS) + `Authorization: Bearer` | ❌ **No** | Sí (si hay XSS, se roba el token mientras viva la pestaña) | El header `Authorization` **no se adjunta solo**: lo tiene que poner *tu* código. El sitio atacante no tiene el token ⇒ no puede firmar la petición. |
| **JWT en `localStorage`** + `Authorization: Bearer` | ❌ No | **Peor** | Tampoco hay envío automático (no CSRF), pero `localStorage` es **legible por cualquier JS**: un XSS roba el token y además **persiste** entre pestañas/recargas. |

**Lectura clave:**
- **Cookies** → el riesgo que domina es **CSRF** (envío automático). Se arregla con token anti-CSRF + `SameSite` + `HttpOnly`.
- **Tokens en header (`Authorization`)** → **CSRF deja de aplicar** porque nada adjunta el token automáticamente. Pero el riesgo se **mueve a XSS**: si hay XSS, el token es robable (peor aún en `localStorage` por ser persistente y legible).

No hay opción gratis: elegís **qué clase de ataque** tenés que defender. Cookie bien endurecida (HttpOnly + SameSite + anti-CSRF) suele ser la opción más defendible para una app web.

---

## 5. ¿CORS protege contra CSRF? **No (es un malentendido muy común).**

CORS controla **quién puede LEER la respuesta** de una petición cross-origin. **No controla si la petición se ejecuta.**

**Qué bloquea CORS:**
- Que el JS del sitio atacante **lea** la respuesta de la API (por eso el atacante no ve el resultado ni roba datos de la respuesta).

**Qué NO bloquea CORS:**
- Que la petición **llegue y se ejecute** en el servidor. En un CSRF el atacante **no necesita leer** la respuesta: le alcanza con el efecto (el débito ya ocurrió).

### Peticiones simples vs. preflight

- Una **petición simple** (métodos `GET`/`POST`/`HEAD` + `Content-Type` ∈ {`application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`}) se **envía directo, sin preflight**. El navegador la manda y *después* aplica CORS solo para decidir si deja leer la respuesta. **La acción ya se ejecutó.**
- `PaymentForm.jsx` usa `Content-Type: application/x-www-form-urlencoded` → **cae justo en el caso "simple"** → **no hay preflight** → CORS no interviene *antes* de ejecutar. Por eso el ataque funciona.
- El **preflight** (`OPTIONS`) solo se dispara con peticiones "no simples" (p. ej. `Content-Type: application/json`, o un header custom como `X-CSRF-Token`). Ahí el navegador **pregunta primero** y, si el origen del atacante no está permitido, **ni envía** la petición real.

> **`AllowCredentials` + origen específico** permite que *tu propia SPA* use la sesión cross-origin; **no** frena al atacante, porque este usa una petición simple que ni pasa por el chequeo de CORS antes de ejecutarse.

**Efecto colateral útil:** forzar `Content-Type: application/json` hace que la petición **deje de ser simple** y exija preflight. Es una barrera, pero **no es suficiente por sí sola** como defensa CSRF (el token sigue siendo necesario).

---

## 6. Solución para ESTE stack (React + ASP.NET Core)

Patrón recomendado: **Double-Submit Cookie / token anti-CSRF de ASP.NET Core Antiforgery**, combinado con cookies endurecidas.

### 6.1 Flags de cookie

```http
# Cookie de sesión / auth
Set-Cookie: .Bitsion.Session=...; Path=/; Secure; HttpOnly; SameSite=Lax

# Cookie con el token anti-CSRF (LEGIBLE por JS -> NO HttpOnly)
Set-Cookie: XSRF-TOKEN=<valor>; Path=/; Secure; SameSite=Lax
```

- **`HttpOnly`** en la de sesión: JS no la lee (defensa de profundidad ante XSS).
- **`Secure`**: solo por HTTPS.
- **`SameSite=Lax`** (o `Strict`): el navegador **no envía la cookie en POST cross-site** → corta el CSRF clásico desde `premios-gratis.example`. *(Ojo con el caso del punto 7.)*
- La cookie **`XSRF-TOKEN`** es deliberadamente **legible** (no HttpOnly) para que React la lea y la copie a un header.

> Nota sobre cookies cross-subdominio: si `app.*` y `api.*` son hosts distintos, para que la cookie viaje en el `fetch` cross-origin suele configurarse `Domain=.bitsion.example` y, en navegadores modernos, el envío cross-site exige `SameSite=None; Secure`. Eso **reabre** CSRF a nivel navegador y hace que el **token anti-CSRF sea obligatorio**, no opcional. (Lo más robusto: servir SPA y API bajo el **mismo origen** vía reverse proxy, p. ej. `app.bitsion.example/api`, y usar `SameSite=Strict`.)

### 6.2 Backend ASP.NET Core (Antiforgery)

```csharp
builder.Services.AddAntiforgery(o =>
{
    o.HeaderName = "X-XSRF-TOKEN";          // el header que React enviara
    o.Cookie.Name = "XSRF-TOKEN";
    o.Cookie.SameSite = SameSiteMode.Lax;
    o.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    // o.Cookie.HttpOnly se deja en false: React debe poder leerla
});

// Endpoint para que la SPA obtenga/renueve el token
app.MapGet("/api/antiforgery/token", (IAntiforgery af, HttpContext ctx) =>
{
    var tokens = af.GetAndStoreTokens(ctx);   // setea la cookie XSRF-TOKEN
    return Results.Ok(new { token = tokens.RequestToken });
});

// Validar en toda accion que modifica estado
app.MapPost("/api/payments", async (HttpContext ctx, IAntiforgery af, PaymentDto dto) =>
{
    await af.ValidateRequestAsync(ctx);       // 400 si falta/ no coincide el token
    // ... procesar pago
    return Results.Ok();
});
```

Y CORS acompañando (defensa en capas):

```csharp
builder.Services.AddCors(o => o.AddPolicy("spa", p => p
    .WithOrigins("https://app.bitsion.example")
    .AllowCredentials()
    .WithHeaders("Content-Type", "X-XSRF-TOKEN")));  // header custom => fuerza preflight
```

### 6.3 Frontend React: wrapper de `fetch`

**Dónde se guarda el token:** el backend lo deja en la cookie legible `XSRF-TOKEN`; React la lee y la copia al header `X-XSRF-TOKEN` en **cada** petición que modifica estado.

```js
// api.js  --  wrapper central de fetch
function getCookie(name) {
  return document.cookie
    .split('; ')
    .find((c) => c.startsWith(name + '='))
    ?.split('=')[1];
}

const UNSAFE = new Set(['POST', 'PUT', 'PATCH', 'DELETE']);

export async function apiFetch(path, options = {}) {
  const method = (options.method || 'GET').toUpperCase();
  const headers = new Headers(options.headers || {});

  if (UNSAFE.has(method)) {
    const token = getCookie('XSRF-TOKEN');
    if (token) headers.set('X-XSRF-TOKEN', decodeURIComponent(token));
  }

  return fetch(`https://api.bitsion.example${path}`, {
    ...options,
    method,
    credentials: 'include',   // seguimos usando la cookie de sesion
    headers,
  });
}
```

Equivalente con **axios** (interceptor):

```js
import axios from 'axios';

export const api = axios.create({
  baseURL: 'https://api.bitsion.example',
  withCredentials: true,
  xsrfCookieName: 'XSRF-TOKEN',       // axios lo hace casi solo:
  xsrfHeaderName: 'X-XSRF-TOKEN',     // lee la cookie y pone el header
});
```

`PaymentForm.jsx` corregido:

```js
import { apiFetch } from './api';

async function pay(e) {
  e.preventDefault();
  await apiFetch('/api/payments', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },  // deja de ser "simple" => preflight
    body: JSON.stringify({ to, amount }),
  });
}
```

**Por qué funciona:** el atacante **no puede leer** la cookie `XSRF-TOKEN` de otro origen (Same-Origin Policy) ni adivinar su valor, así que **no puede poner el header `X-XSRF-TOKEN`**. Sin ese header, `ValidateRequestAsync` responde **400** y el pago falsificado no procede. Además, el `Content-Type: application/json` + header custom fuerza **preflight**, que CORS rechaza para el origen del atacante.

### Capas resultantes (defensa en profundidad)
1. `SameSite=Lax/Strict` → el navegador ni manda la cookie en POST cross-site.
2. Token anti-CSRF (double-submit) → aunque la cookie llegara, falta el header secreto.
3. `Content-Type: application/json` + header custom → fuerza preflight; CORS rechaza el origen.
4. `HttpOnly` + CSP → reducen el impacto de un XSS que intente leer/abusar.

---

## 7. Bonus: atacante en el **mismo sitio** (`blog.bitsion.example` comprometido)

Si el atacante controla un **subdominio** del mismo *site* registrable (`bitsion.example`), el escenario cambia:

- **`SameSite` ya NO alcanza.** `SameSite` razona por **site registrable**, no por host. `blog.bitsion.example` y `api.bitsion.example` son el **mismo site** → el navegador considera la petición **same-site** → **`SameSite=Lax/Strict` SÍ envía la cookie**. La barrera principal del punto 6 se cae.
- Si la cookie de sesión tiene `Domain=.bitsion.example`, viaja a `api.*` también desde `blog.*`.

**Qué SÍ sigue protegiendo:**
- **El token anti-CSRF (double-submit).** El JS de `blog.bitsion.example` **no puede leer** la cookie `XSRF-TOKEN` de `api.bitsion.example`: son **orígenes distintos** y la Same-Origin Policy (que razona por **origen** = esquema+host+puerto, no por site) le impide leer `document.cookie` del otro origen. Sin el valor del token no puede armar el header → 400.
  - *Requiere* que la cookie del token **no** sea compartida de forma legible entre subdominios (no uses `Domain=.bitsion.example` para `XSRF-TOKEN`; dejala host-only de `api.*`).
- **Validar `Origin`/`Referer`** en el backend como chequeo extra: rechazar si `Origin` no es exactamente `https://app.bitsion.example`.
- **CSP y aislamiento de subdominios** para que `blog.*` ni siquiera pueda ser comprometido para servir este HTML (y `Content-Type: application/json` + preflight sigue sumando).

**Conclusión del bonus:** contra un subdominio hermano comprometido, **`SameSite` deja de ser suficiente** y el **token anti-CSRF por-origen pasa a ser la defensa imprescindible**, idealmente reforzado con validación de `Origin` server-side. Es el argumento más fuerte para **no** depender de una sola capa.

---

## TL;DR para el equipo
1. CSRF ≠ XSS. React/JSX no protege contra CSRF.
2. La cookie viaja por **destino**, no por origen → el atacante la usa a ciegas.
3. CORS protege la **lectura**, no la **ejecución**; las peticiones simples ni pasan por preflight.
4. Arreglo: **token anti-CSRF (Antiforgery) + header custom + `SameSite` + `HttpOnly` + `Secure`**, y validar `Origin`.
5. Cookie → riesgo CSRF; token en header/localStorage → riesgo XSS. Elegís qué defender; endurecé en capas.
