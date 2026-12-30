# blood-http-cache

[![Blood checks](https://github.com/mstuart/blood-http-cache/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/mstuart/blood-http-cache/actions/workflows/check.yml)

Decide whether a private HTTP client can reuse a GET response, send an ETag for validation, or fetch a new copy. You keep the body and headers alongside the metadata that `httpcache` returns.

[Install](#install) · [Get started](docs/pages/start.md) · [Caching guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](#run-all-examples)

## When does a response go stale?

An origin returns `Age: 5` and `Cache-Control: private, max-age=60`. Your request took two seconds. How much time do you have left?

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

At receipt the response is seven seconds old. Eight seconds later, `.Hit(15)` tells you to reuse the body and set `Age: 15`. At time 155 the age reaches 60. This response has no ETag, so the client needs a full fetch.

## Install

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. Run the following commands in the directory containing your application's `package.blood`.

```sh
blood pkg add https://github.com/mstuart/blood-http-cache.git --name=httpcache --rev=4558d6b690e3e378b79aa3f47c2d685fc48213de
blood check --frozen
```

The first install fetches [blood-http-headers](https://github.com/mstuart/blood-http-headers) as a dependency. Neither package needs runtime capabilities. Commit `package.blood` and `package.lock` together.

Save [this test](examples/fresh_tests.blood) in your package's source directory. Replace `namespace examples` with your package's namespace and run `blood test --engine native --frozen`. To start from an empty directory, follow [Get started](docs/pages/start.md).

## Choose the next request

| Result | What the client should do |
| --- | --- |
| `.Hit(age)` | Return the matching body and update the Age field. |
| `.Revalidate(tag)` | Use the exact ETag in `If-None-Match`. Keep its quotes and any `W/` prefix. |
| `.Fetch` | Try another variant or send a complete GET. |
| `.OnlyIfCachedMiss` | Try another cached variant. If none matches, report an offline miss. |

Call `missing(request)?` when you have no candidates. It checks `only-if-cached` before you go to the network.

## What to store

Use a separate cache for each user or security context. Supply the full URI, the combined Cache-Control value, and the other request fields in wire order. Mark responses that set cookies. The library skips requests with credentials in `Authorization` or `Cookie`, but it can't infer which custom headers identify a tenant.

Keep a returned `Entry` with the exact representation it describes. Discard candidates that fail validation. Your application handles eviction, invalidation after writes and merging headers after a 304. The policy requires explicit `max-age` for fresh reuse and never serves stale content. It doesn't implement shared caching or heuristic expiration.

## Try another case

- [Select the right language](examples/vary_tests.blood) when the origin sends `Vary: Accept-Language`.
- [Revalidate an expired entry](examples/validate_tests.blood) with a weak ETag.
- [Respect a minimum freshness window](examples/reuse_tests.blood) when the caller must stay offline.
- [Handle an empty cache](examples/offline_tests.blood) without making a request.

## Run all examples

From the repository root, run the [example project](examples/) with its [pinned dependencies](examples/package.blood). The first run needs GitHub access.

```sh
cd examples
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=5` and `failed=0`. To test local changes, return to the repository root and run `bash scripts/check-examples.sh`.

## Verify a checkout

From the library root, run the package tests and then the examples. The examples script installs your working source in a temporary project with a fresh package cache. It needs network access to fetch dependencies.

```sh
blood pkg fetch
blood check --frozen
blood lint --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

### Preview the documentation

Use Node.js 24, npm, and Info-ZIP. Run these commands from the library root and open [the local site](http://127.0.0.1:4184).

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
