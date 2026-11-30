# JSGoFrame

A web framework for [JSGo](https://github.com/jsgo-prog-lang/jsgo). Routing, security headers, CORS, rate limiting, validation, and request logging — with an Express-style API, but stricter and safer by default.

```jsgo
import "JSGoFrame";

function main() {
    let app = JSGoFrame.newApp();

    app.get("/", (ctx) => {
        return ctx.text(200, "hello, world");
    });

    app.listen("127.0.0.1:8080");
}
```

## Why JSGoFrame

Express is a great starting point, and JSGoFrame borrows its shape: a small `App`, a chain of middleware, handlers that take a context and return a response. The differences are deliberate:

- **Security headers on every response, by default.** `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Content-Security-Policy` and friends are stamped by every response builder. You do not opt in; you opt out per route if you must.
- **No silent coercion.** JSGo has no implicit conversions, so a handler that returns the wrong type fails to compile. Validation errors are collected, not thrown.
- **Errors are values.** There is no `try/catch` and no unhandled rejection. A handler returns a `Response`; middleware short-circuits by returning without calling `next(ctx)`. Nothing throws across the boundary.
- **Request IDs everywhere.** Every request gets an `X-Request-Id` (honouring a safe client-supplied one), echoed on the response and written to the access log, so a response can be traced back to a log line.
- **Honest about limits.** JSGo's HTTP server exposes no peer address, so JSGoFrame ships a **global** fixed-window rate limiter and says so. It does not pretend to do per-IP limiting.
- **No `next()` callback.** Middleware is a plain function `function(Ctx, function(Ctx): Response): Response`. Short-circuiting is a return value, not a forgotten call.

## Install

```bash
jsgo get github.com/jsgo-prog-lang/JSGoFrame
```

```jsgo
import "JSGoFrame";

function main() {
    let app = JSGoFrame.newApp();
    // ...
}
```

The plain import binds the repository's last path segment as the call namespace (`JSGoFrame`). The star form (`import * as frame from "..."`) and the named form (`import { newApp } from "..."`) work too.

## Quick start

```jsgo
import "JSGoFrame";
import "http";
import "json";

function main() {
    let app = JSGoFrame.newApp();

    // A route with a path parameter. The handler's parameter type is
    // inferred from app.get's signature, so you never need to spell
    // JSGoFrame.Ctx yourself.
    app.get("/users/:id", (ctx) => {
        let id = ctx.param("id");
        return ctx.json(200, json.stringify({"id": id}));
    });

    // Middleware: runs before every handler on its path. It receives
    // the context and the next handler; returning without calling
    // next(ctx) short-circuits the chain.
    app.use((ctx: Ctx, next: function(Ctx): Response): Response => {
        if (ctx.header("authorization") == "") {
            return ctx.error(401, "unauthorized", "missing Authorization header");
        }
        return next(ctx);
    });

    let r = app.listen("127.0.0.1:8080");
    if (!r.isOk()) {
        println("serve failed: " + r.error());
    }
}
```

## Routing

```jsgo
app.get(path, handler);
app.post(path, handler);
app.put(path, handler);
app.delete(path, handler);
app.patch(path, handler);
app.handle("OPTIONS", path, handler);   // any method
```

Paths may contain:

- named parameters: `/users/:id` — captured into `ctx.param("id")`;
- wildcards: `/files/*rest` — captures the remainder, including slashes, into `ctx.param("rest")`.

Routing is **specificity-ordered**, not registration-ordered: `/users/:id` beats `/users/*`, and `/users/admin` beats `/users/:id`. Registering a second handler for the same method and path replaces the first.

```jsgo
let m = app.match("GET", "/users/42");   // { kind, route, params, allowed }
```

## The context

Every handler receives a `Ctx`:

| Member | Meaning |
| --- | --- |
| `ctx.method`, `ctx.path`, `ctx.query` | request line and parsed query map |
| `ctx.headers` | request headers (names arrive lowercased) |
| `ctx.request.body` | request body |
| `ctx.params` | captured path parameters |
| `ctx.requestId` | the request id for this request |
| `ctx.out` | response headers accumulated by `setHeader` |
| `ctx.param(name)` | a captured path parameter (or `""`) |
| `ctx.queryValue(name)` | a query value (or `""`) |
| `ctx.queryInt(name)` | a query value parsed as `int32` (`Result`) |
| `ctx.header(name)` | a request header, case-insensitively (or `""`) |
| `ctx.setHeader(name, value)` | add a response header |

## Response builders

```jsgo
ctx.json(status, body);          // application/json; charset=utf-8
ctx.text(status, body);          // text/plain; charset=utf-8
ctx.html(status, body);          // text/html; charset=utf-8
ctx.noContent();                 // 204
ctx.redirect(status, location);  // sets Location
ctx.error(status, code, msg);    // {"error": msg, "code": code, "requestId": ...}
ctx.buildResponse(status, contentType, body);
```

Every builder stamps the security headers, your `setHeader` additions, and `X-Request-Id`. The `error` envelope uses a stable `code` so a client can branch on it instead of matching prose.

## Middleware

```jsgo
app.use((ctx, next) => { ...; return next(ctx); });
```

Middleware is a plain function `function(Ctx, function(Ctx): Response): Response`. It receives the context and the next handler; returning without calling `next(ctx)` short-circuits the chain (the response you built is what goes out). Middleware runs in registration order, outermost-first.

```jsgo
let m = app.match("GET", "/api/users/42");   // { kind, route, params, allowed }
```

## Security

```jsgo
JSGoFrame.applySecurityHeaders(headers);   // the full default set
JSGoFrame.corsSameOrigin();                // same-origin only (default)
JSGoFrame.corsOpen();                      // any origin
JSGoFrame.corsWith(origins, methods, headers);
JSGoFrame.preflight(ctx);                  // answers an OPTIONS preflight
```

`Cors` is a struct (`enabled`, `origins`, `methods`, `headers`, `credentials`, `maxAge`). Build one with `corsSameOrigin()`, `corsOpen()`, or `corsWith(origins, methods, headers)`. Origin matching is exact — `"https://app.example.com"` does **not** match `"https://app.example.com.evil.test"`. Unlisted origins get no `Access-Control-Allow-Origin` header, so the browser blocks the request.

`new JSGoFrame.RateLimiter(windowMs, max)` is a fixed-window limiter. Because JSGo's HTTP server exposes no peer address, it is **global**, not per-IP — one bucket for the whole process. Document this honestly to your users.

`defaultBodyLimit` is 1 MiB. `app.serve` returns `413 Payload Too Large` when a request exceeds it.

## Validation

```jsgo
let v = JSGoFrame.newValidator();
v.required("title", body);
v.minLength("title", body, 3);
v.maxLength("title", body, 200);
v.inRange("age", age, 0, 120);
v.oneOf("status", status, ["open", "closed"]);
v.isEmail("contact", email);
if (!v.ok()) {
    return ctx.error(400, "validation_failed", v.firstError());
}
```

`Validator` collects every problem instead of stopping at the first, so a client gets the full list. `v.allErrors()` returns the `[]string` of messages.

## Logging

```jsgo
JSGoFrame.logAccess(ctx, status, durationMs);   // one structured line
JSGoFrame.logGuard(ctx, "rate_limiter", 429);   // "msg=blocked reason=rate_limiter ..."
```

Access lines include method, path, status, duration, and request id. Guards (rate limit, CORS refusal, body limit) log a separate line so they are easy to grep for.

## Examples

See `examples/todo/` for a small JSON API built on JSGoFrame.

## Develop

```bash
jsgo check          # parse and type-check
jsgo fmt            # rewrite to the house style (idempotent)
jsgo lint --strict  # soundness warnings as failures
jsgo test           # run Test* functions under tests/
jsgo doc            # regenerate doc/API.md
```

## License

MIT — see [`LICENSE`](LICENSE).
