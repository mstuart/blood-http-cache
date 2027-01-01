# Caching guide

Track age, separate variants, and send a validator when a stored response goes stale.

Run `bash scripts/check-examples.sh` in the library root to run all examples together in a temporary consumer package. Start with the [installation instructions](start.md).

## Calculate the age

Use the larger of the apparent age at receipt and the Age value plus the request duration. Then add the time spent in storage. With a 60-second lifetime and seven seconds of age at receipt, the entry has 53 seconds left. At exactly 60 seconds it needs validation or a new request.

## Store a representation

Use one cache per security context. Pass a complete GET with an exact URI, including the origin and query if the cache spans multiple origins. Put the combined `Cache-Control` field in `control`. Pass the remaining validated request fields in `fields` in wire order. Keep repeated values separate. Mark any response with `Set-Cookie` by setting `set_cookie`. Supply the combined `Vary` value and the exact ETag, including quotes.

Use whole seconds on a common time base for `sent`, `received`, `date` and `now`. Parse `Date` as Unix seconds and `Age` as a nonnegative count. Bypass caching when input fields are invalid or ambiguous.

Call `store` for the 200 response. Keep each returned entry with its own body and response headers. On `.None`, skip storage. On an error, discard that candidate. Invalidate affected entries on writes and when a new response forbids storage. The package provides policy only. It never stores bodies, sends requests, or runs eviction.

## Read a candidate

| Decision            | Next action                                                         |
| ------------------- | ------------------------------------------------------------------- |
| `.Hit(age)`         | Return the stored representation and update the Age field.          |
| `.Revalidate(tag)`  | Send `If-None-Match` with this exact value.                         |
| `.Fetch`            | Fetch a complete response if no other candidate matches.            |
| `.OnlyIfCachedMiss` | Keep the request offline and report a miss if no candidate matches. |

After a 304 response, [match its validators to a stored response](https://www.rfc-editor.org/rfc/rfc9111#section-4.3.4). Merge the headers according to [RFC 9111 section 3.2](https://www.rfc-editor.org/rfc/rfc9111#section-3.2), keep the matching body, and call `store` with the original unconditional request, the merged 200 metadata and fresh timings. If the merge is ambiguous, fetch a full response.

## Know the scope

The policy uses explicit `max-age`, `no-cache`, `no-store`, `min-fresh` and `only-if-cached`. It supports weak and strong ETags. It never serves stale responses, even with `max-stale` or `stale-if-error`. Without a freshness lifetime, an ETag allows revalidation only. There is no heuristic freshness, shared-cache mode, range combination, Expires or Last-Modified handling.

Requests with authorization, cookies, Pragma, ranges or conditional headers bypass storage and reuse. The same applies to responses with `Set-Cookie`, `Vary: *` or `Vary: Cache-Control`. Exact field comparison may cause extra misses. Keep custom authentication headers and tenant data out of shared storage. See [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111) for the full caching model.

## Keep language variants separate

Keep one entry per representation. A missing header and an empty header are different. Value order matters for repeated fields.

```blood
namespace examples

test "keep language variants separate" {
    let en = httpcache.Request {
        uri: "/books",
        fields: [httpcache.Field { name: "Accept-Language", value: "en" }],
    }
    let de = httpcache.Request {
        uri: "/books",
        fields: [httpcache.Field { name: "accept-language", value: "de" }],
    }
    let reply = httpcache.Response {
        sent: 0, received: 1,
        vary: .Some("Accept-Language"), control: .Some("max-age=300"),
    }
    let .Some(entry) = httpcache.store(en, reply)? else { assert false; return }
    assert entry.lookup(en, 3)? == .Hit(3)
    assert entry.lookup(de, 3)? == .Fetch
}
```

## Select the If-None-Match validator

Use the returned tag as the exact If-None-Match value. A 304 requires a metadata merge before you can refresh the stored entry.

```blood
namespace examples

test "select the If-None-Match validator" {
    let get = httpcache.Request { uri: "/inventory" }
    let reply = httpcache.Response {
        sent: 0, received: 0, etag: .Some("W/\"blue\""),
        control: .Some("max-age=30"),
    }
    let .Some(entry) = httpcache.store(get, reply)? else { assert false; return }
    assert entry.lookup(get, 29)? == .Hit(29)
    assert entry.lookup(get, 30)? == .Revalidate("W/\"blue\"")
}
```

## Respect an offline request

Return a miss without contacting the origin when only-if-cached rules out a network request.

```blood
namespace examples

test "respect an offline request" {
    let get = httpcache.Request { uri: "/books", control: .Some("only-if-cached") }
    assert httpcache.missing(get)? == .OnlyIfCachedMiss
}
```

## Keep a copy usable for five more seconds

An offline caller needs at least five seconds of freshness. The entry is five seconds old at receipt. At time 32 it still qualifies, including the exact boundary. At 33 it remains fresh for an ordinary GET but fails the offline caller's stricter requirement. At 37 even the ordinary GET needs to revalidate.

```blood
namespace examples

test "keep an offline read offline when the cached copy expires" {
    let request = httpcache.Request { uri: "/forecast" }
    let response = httpcache.Response {
        sent: 10, received: 12, age: 3,
        control: .Some("max-age=30"), etag: .Some("\"sunny\""),
    }
    let assert .Some(entry) = httpcache.store(request, response)?
    let offline = httpcache.Request {
        uri: "/forecast", control: .Some("only-if-cached, min-fresh=5"),
    }

    assert entry.lookup(offline, 32)? == .Hit(25)
    assert entry.lookup(offline, 33)? == .OnlyIfCachedMiss
    assert entry.lookup(request, 33)? == .Hit(26)
    assert entry.lookup(request, 37)? == .Revalidate("\"sunny\"")
}
```

See the [API reference](api.md) for signatures and error handling.

## Diagnose an offline miss

A request with `min-fresh=30, only-if-cached` cannot use a response with 28 seconds left. In that case `freshness(now)` returns `.Fresh(28)`, `explain(request, now)` returns `.MinFresh`, and `lookup(request, now)` returns `.OnlyIfCachedMiss`. Log the reason and follow the lookup decision.

Within one cache partition, use `same_variant` to find a replacement slot when a new response lists the same Vary fields in another order. If the set of dimensions changes, invalidate obsolete candidates according to the storage policy. A request that matches the stored variant may still require revalidation.
