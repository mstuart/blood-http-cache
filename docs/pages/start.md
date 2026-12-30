# Get started

Decide whether a private HTTP client can reuse a GET response, send an ETag for validation, or fetch a new copy. You keep the body and headers alongside the metadata that `httpcache` returns.

## Create a test project

Install [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, curl, and a supported C compiler. Run these commands in a Bash shell. They create a temporary directory and leave your current project unchanged.

```sh
work=$(mktemp -d)
cd "$work"
git init -q
cat > package.blood <<'BLOOD'
Package {
    name: "examples"
    toolchain: "0.0.27"
    caps: []
}
BLOOD
blood pkg add https://github.com/mstuart/blood-http-cache.git --name=httpcache --rev=4558d6b690e3e378b79aa3f47c2d685fc48213de
curl -fsSLo fresh_tests.blood https://raw.githubusercontent.com/mstuart/blood-http-cache/4558d6b690e3e378b79aa3f47c2d685fc48213de/examples/fresh_tests.blood
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=1` and `failed=0`. After the initial fetch, you can rerun the test with `--offline`. The test uses fixed inputs and no network services.

## When does a response go stale?

An origin returns `Age: 5` and `Cache-Control: private, max-age=60`. Your request took two seconds. How much time do you have left? This is the complete `fresh_tests.blood` file you just ran.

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

If you see `.Fetch` earlier than expected, include both transit time and the upstream Age when checking your arithmetic. An older Date can increase the age further.

## Add the library to an existing project

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. Run the following commands in the directory containing your application's `package.blood`.

```sh
blood pkg add https://github.com/mstuart/blood-http-cache.git --name=httpcache --rev=4558d6b690e3e378b79aa3f47c2d685fc48213de
blood check --frozen
```

The first install fetches [blood-http-headers](https://github.com/mstuart/blood-http-headers) as a dependency. Neither package needs runtime capabilities. Commit `package.blood` and `package.lock` together.

## Run all examples

You can run the [example project](https://github.com/mstuart/blood-http-cache/tree/main/examples) with its own `package.blood`. Extract the example ZIP into an empty directory and run these commands there. Git needs access to GitHub for the first install.

<!-- examples -->

```sh
git init -q
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=5` and `failed=0`. Once the dependencies are cached, rerun the tests with `blood test --engine native --frozen --offline`.

## Explore the source

<!-- download -->

See the [guide](guide.md) for more cases and the [API reference](api.md) for signatures and error handling.
