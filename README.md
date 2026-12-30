# blood-http-cache

Decide whether a private client can reuse a complete GET response. Match the URI and `Vary` fields, calculate the current age, and select an ETag for revalidation. Your application keeps the response body.

[Get started](docs/pages/start.md) · [Caching guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](examples/)

## Verify the package

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The package requests no capabilities. The first fetch downloads a pinned revision of [blood-http-headers](https://github.com/mstuart/blood-http-headers).

```sh
blood pkg fetch
blood check --frozen
blood lint --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

## Install in an application

Use a Git checkout of the package. If you extracted a source archive, create a local revision in that directory first.

```sh
git init -b main
git add -- src package.blood package.lock LICENSE
git commit -m "Import blood-http-cache 0.1.0"
```

From your application's root, use the absolute path to that checkout. Use a path without spaces.

```sh
lib=/absolute/path/to/blood-http-cache
blood pkg add "file://$lib" --name=httpcache --rev="$(git -C "$lib" rev-parse HEAD)"
blood check --frozen
```

For a shared project, pin a Git URL and revision available to every contributor. Commit `package.blood` and `package.lock` together.

## Try the package

Save this test as `fresh_tests.blood` in the source directory of a package named `examples`. Change the namespace if your package has a different name. Run `blood test --engine native --frozen`.

```blood
namespace examples

test "account for origin age and transit time" {
    let get = httpcache.Request { uri: "https://example.org/books" }
    let reply = httpcache.Response {
        control: .Some("private, max-age=60"),
        sent: 100, received: 102, age: 5,
    }
    let .Some(entry) = httpcache.store(get, reply)? else { assert false; return }
    assert entry.lookup(get, 110)? == .Hit(15)
    assert entry.lookup(get, 155)? == .Fetch
}
```

## Store a representation

Use one cache per security context. Pass a complete GET with an exact URI, including the origin and query if the cache spans multiple origins. Put the combined `Cache-Control` field in `control`. Pass the remaining validated request fields in `fields` in wire order. Keep repeated values separate. Mark any response with `Set-Cookie` by setting `set_cookie`. Supply the combined `Vary` value and the exact ETag, including quotes.

Use whole seconds on a common time base for `sent`, `received`, `date` and `now`. Parse `Date` as Unix seconds and `Age` as a nonnegative count. Bypass caching when input fields are invalid or ambiguous.

Call `store` for the 200 response. Keep each returned entry with its own body and response headers. On `.None`, skip storage. On an error, discard that candidate. Invalidate affected entries on writes and when a new response forbids storage. The package provides policy only. It never stores bodies, sends requests, or runs eviction.

## Read a candidate

| Decision | Next action |
| --- | --- |
| `.Hit(age)` | Return the stored representation and update the Age field. |
| `.Revalidate(tag)` | Send `If-None-Match` with this exact value. |
| `.Fetch` | Fetch a complete response if no other candidate matches. |
| `.OnlyIfCachedMiss` | Keep the request offline and report a miss if no candidate matches. |

After a 304 response, merge headers according to [RFC 9111 section 3.2](https://www.rfc-editor.org/rfc/rfc9111#section-3.2), keep the matching body, and call `store` with the original unconditional request, the merged 200 metadata and fresh timings. If the merge is ambiguous, fetch a full response.

## Know the scope

The policy uses explicit `max-age`, `no-cache`, `no-store`, `min-fresh` and `only-if-cached`. It supports weak and strong ETags. It never serves stale responses, even with `max-stale` or `stale-if-error`. Without a freshness lifetime, an ETag allows revalidation only. There is no heuristic freshness, shared-cache mode, range combination, Expires or Last-Modified handling.

Requests with authorization, cookies, Pragma, ranges or conditional headers bypass storage and reuse. The same applies to responses with `Set-Cookie`, `Vary: *` or `Vary: Cache-Control`. Exact field comparison may cause extra misses. Keep custom authentication headers and tenant data out of shared storage. See [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111) for the full caching model.

## Build the documentation

Use Node.js 24, npm, and Info-ZIP. From the repository root, run these commands and open [the local site](http://127.0.0.1:4184).

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

## License

[MIT](LICENSE) © 2026 mstuart.
