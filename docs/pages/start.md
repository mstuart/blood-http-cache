# Get started

Decide when to reuse or revalidate HTTP responses in Blood with explicit freshness, Vary matching and cache validators.

<!-- download -->

## Verify your checkout

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a supported C compiler. Extract the source archive and run these commands in the library directory.

```sh
blood pkg fetch
blood check --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

The script uses a temporary application and a fresh package cache. Allow Git access to fetch any dependencies. The examples use local fixtures.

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

Read the [guide](guide.md) for more examples and the [API reference](api.md) for signatures.
