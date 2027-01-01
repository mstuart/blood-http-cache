# API reference

Use the `httpcache` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

Each candidate accepts a URI of 16,384 bytes and up to 256 request fields totaling 65,536 bytes. Field names have a 256-byte limit, values 16,384 bytes, ETags 8,192 bytes, and Vary 64 unique names. Use complete, validated GETs and a separate storage partition for each security context.

## Functions and methods

### Entry.explain

Get the first policy reason for a decision without exposing the URI, request values or ETag. Use `lookup` to select the action, including offline handling.

```text
pub fn Entry.explain(entry: Entry, request: Request, now: u64) -> Reason fails { Error }
```

### Entry.freshness

Get the seconds until expiry or elapsed since expiry. This reports age relative to lifetime only. For example, a fresh response can require validation.

```text
pub fn Entry.freshness(entry: Entry, now: u64) -> Freshness fails { Error }
```

### Entry.matches

Check the URI, Vary fields and request eligibility without consulting a clock. A match still needs `lookup` before reuse.

```text
pub fn Entry.matches(entry: Entry, request: Request) -> bool fails { Error }
```

### Entry.same_variant

Compare exact URIs, Vary name sets and corresponding values. The order of distinct field names is irrelevant. Order within a repeated field matters. Only compare entries within one cache partition.

```text
pub fn Entry.same_variant(entry: Entry, other: Entry) -> bool
```

### Entry.vary_names

Get a copy of the normalized Vary names in first-seen order. This excludes the stored request values.

```text
pub fn Entry.vary_names(entry: Entry) -> Vec<str>
```

### Entry.age

Return the Age to send on a cache hit. Overflow saturates instead of wrapping.

```text
pub fn Entry.age(entry: Entry, now: u64) -> u64 fails { Error }
```

### Entry.lookup

Decide whether a candidate can satisfy this GET. Always check Vary before returning an ETag so validators cannot leak between representations.

```text
pub fn Entry.lookup(entry: Entry, request: Request, now: u64) -> Decision fails { Error }
```

### missing

Resolve a cache miss when no matching candidate exists.

```text
pub fn missing(request: Request) -> Decision fails { Error }
```

### store

Consider one complete GET response. None means do not store it.

```text
pub fn store(request: Request, response: Response) -> Option<Entry> fails { Error }
```

## Types and errors

### Freshness and Reason

```text
pub enum Freshness { Fresh(u64), Stale(u64) }
pub enum Reason {
    Fresh, Ineligible, NoStore, DifferentUri, DifferentVariant,
    RequestNoCache, ResponseNoCache, Expired, MaxAge, MinFresh,
}
```

At the exact expiry boundary the result is `.Stale(0)`. Request field limits and conflicting Cache-Control sources are checked even for an empty URI, a no-store lookup, a non-200 response or a response setting cookies.

### Decision

`Hit` carries the current age in seconds. `Revalidate` carries the matching ETag. `OnlyIfCachedMiss` rules out a network request. See [how to act on each result](guide.md#read-a-candidate).

```text
pub enum Decision {
    Hit(u64)
    Revalidate(str)
    Fetch
    OnlyIfCachedMiss
}
```

### Entry

Private GET metadata only. The caller stores and invalidates the body.

```text
pub struct Entry  // opaque
```

### Error

```text
pub enum Error {
    InvalidDirective
    InvalidVary
    InvalidValidator
    InvalidTiming
    TooLarge
}
```

### Field

A complete request field in wire order, with no merging of repeated values.

```text
pub struct Field {
    pub name: str
    pub value: str
}
```

### Request

Use an exact URI including the query. The request must already be a GET.

```text
pub struct Request {
    pub uri: str
    pub fields: Vec<Field> = []
    pub control: Option<str> = .None
}
```

### Response

Use whole seconds on a common time base for `sent`, `received`, `date` and lookup. Pass `age` as a duration. Set `set_cookie` if any Set-Cookie line was present, even if it clears a cookie.

```text
pub struct Response {
    pub status: u16 = 200
    pub control: Option<str> = .None
    pub vary: Option<str> = .None
    pub etag: Option<str> = .None
    pub set_cookie: bool = false
    pub sent: u64
    pub received: u64
    pub date: Option<u64> = .None
    pub age: u64 = 0
}
```

## Recover from an unusable entry

| Error              | What to check                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------ |
| `InvalidDirective` | Pass Cache-Control once through `control`. Check for duplicate directives and invalid arguments. |
| `InvalidVary`      | Check for invalid field names or a wildcard mixed with other names.                              |
| `InvalidValidator` | Pass one quoted ETag. Preserve `W/` if the origin supplied it.                                   |
| `InvalidTiming`    | Keep `sent ≤ received ≤ now`, in whole seconds on the same time base.                            |
| `TooLarge`         | Bypass caching. Truncating a key could match the wrong representation.                           |

A valid response can still yield `.None`. Common reasons include `no-store`, an unsafe request, or a response without a reusable lifetime or validator. Don't fall back to an older stored copy if the response forbids storage.
