# compress

Response compression for [turbine](https://github.com/turbineserver/turbine): a middleware that
compresses the responses of a router's subtree in `gzip` or `deflate` for the clients that accept
it, and decompresses the request bodies clients send compressed. The coding is chosen from the
request's `Accept-Encoding`, q-values and all, and only responses worth compressing are touched: not
small ones, not images, archives and other formats compressed already, not responses that carry a
coding of their own.

```hocon
dependencies {
  compress { git = "github.com/turbineserver/compress", version = "0.0.6" }
}
```

## Using it

`compress(policy)` makes a turbine `Middleware` from a `Compression` policy, attached with `use`
like any other; `compress()` applies the default policy:

```avin
import avin.net.http
import avin.net.http.{Response, ServerRequest}
import dev.turbineserver.compress.{compress, Compression}
import dev.turbineserver.turbine.{get, post, router, scope, use}

report(r: ServerRequest) -> Response = Response.json(200, "[" + "1, ".repeat(400) + "1]")

upload(r: ServerRequest) -> Response = Response.text(200, s"received ${r.body.length} bytes")

val app = router
  get("/health", _ -> Response.text(200, "ok"))
  scope("/api")
    use(compress(Compression(minBytes = 512)))
    get("/report", report)
    post("/upload", upload)

main()
  val table = app.compile().ok.get
  val server = http.serve("127.0.0.1", 8080, table.handle).ok.get
  server.join()
```

Here a client sending `Accept-Encoding: gzip, deflate` is answered `/api/report` in `gzip`, with
`Content-Encoding: gzip` and `Vary: Accept-Encoding`, and one sending none is answered it plain, still
with `Vary`. A `POST /api/upload` whose body is sent with `Content-Encoding: gzip` reaches `upload`
decompressed. `/health` is outside the scope and is never compressed.

As a builder, the same router is
`router().get("/health", …).mount("/api", router().use(compress(Compression(minBytes = 512))).get("/report", report).post("/upload", upload))`.

## The policy

`Compression(...)` takes these options, each with a default:

| Option | Default | Meaning |
|---|---|---|
| `level` | `6` | The compression level, 0 (stored, never smaller) to 9 (smallest). |
| `minBytes` | `1024` | The smallest body compressed; a smaller one is sent as it is. |
| `maxDecodedBytes` | `1048576` | The most a buffered request body may decompress to; past it the request is answered `413`. |
| `decodesRequests` | `true` | Whether request bodies sent in `gzip`, `x-gzip` or `deflate` are decompressed for the handler. |
| `compressible` | `compressibleType` | Whether a response of a media type (lower case, without its parameters) is worth compressing. |

A level outside 0 to 9, or a negative `minBytes` or `maxDecodedBytes`, traps where the policy is
made. `policy.compresses(type)` asks the policy's `compressible`. `compressibleType` says no to images
other than SVG, BMP and icons, to video, audio, fonts other than TrueType and OpenType, archives and
other compressed formats, PDF and `application/octet-stream`, and yes to every other type and to a
response with no type.

**Choosing the coding.** `gzip` (or `x-gzip`) and `deflate` are read from `Accept-Encoding` with
their q-values, `*` standing for any coding the header does not name, and `gzip` chosen where the two
are preferred alike. A coding is used where its q-value is above zero and no lower than identity's,
which is 1 unless the header gives it, or gives `*`, another; codings the middleware does not have,
such as `br`, are passed over. A request that refuses identity (`identity;q=0`, or `*;q=0` without
`identity`) and accepts neither coding is answered `406` before the handler is called; one that
refuses identity and accepts a coding has its response compressed whatever its type or size.

**What is left alone.** A response is sent as the handler answered it, with no `Vary`, where it
answers a `HEAD`, has the status `204`, `206` or `304` (or is an upgrade), carries a `Content-Range`,
a `Content-Encoding` of its own or `Cache-Control: no-transform`, is of a type not worth compressing,
or has a body under `minBytes` (a streamed one only where its length is given). Every other response
says `Vary: Accept-Encoding`, merged into any `Vary` it has.

**A compressed response** has its body replaced by the compressed one (kept as it was where
compressing does not make it smaller), `Content-Encoding` naming the coding, its `Content-Length`
dropped for the server to write the new one, and a strong `ETag` made weak (`"x"` becomes `W/"x"`).
A streamed response stays streamed: it is compressed as the handler writes it, each write sent at
once, and sent chunked, so server-sent events still arrive one by one.

**Request bodies.** A buffered body in `gzip`, `x-gzip` or `deflate` is decompressed whole within
`maxDecodedBytes`, its `Content-Encoding` dropped and its `Content-Length` made the decompressed
length; a corrupt or truncated one is answered `400`, one past the limit `413`, and the handler is not
called. A streamed body is decompressed as the handler reads it, within the limit the handler gives
`bodyReader`, and the server refuses one past that limit or corrupt. `identity` is dropped; any other
coding, or more than one, is answered `415` with `Accept-Encoding: gzip, deflate`.

**Refusals.** Every refusal is rendered by the router's error format, its reason the error's detail,
so under `plainErrors` the body says why:

| Status | Body under `plainErrors` |
|---|---|
| `400` | `the body does not decompress` |
| `406` | `the request accepts neither gzip nor deflate, and refuses an uncompressed response` |
| `413` | `the decompressed body is over the limit of 1048576 bytes` |
| `415` | ``the content coding `br` is not supported`` |
| `415` | ``more than one content coding, `gzip, gzip`, is not supported`` |

A `415` quotes what the client sent, so an error format that writes HTML or JSON escapes the detail.

## Where it applies

The middleware covers every request under the prefix where its router is mounted, the route table's
own `404` and `405` included: they are small and sent as they are with the default error page, and
compressed like any response when a larger error page makes them worth it, the `405` keeping its
`Allow`. A router mounted at `/` shares its parent's prefix, and a `404` there runs only the
middleware the two share: to cover the whole server, `use(compress(…))` in the root router. Covered
twice, a response is compressed once, the outer middleware leaving alone the coding the inner one
gave it.
