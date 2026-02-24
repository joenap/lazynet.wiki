# Advanced Usage

## Custom Headers

Pass `headers` to send the same headers with every request in a batch:

```python
import lazynet

urls = (f"https://api.example.com/items/{i}" for i in range(100))
for response in lazynet.get(urls, headers={"Authorization": "Bearer tok_123"}):
    print(response.status, response.json)
```

## Per-Request Headers

Pass `(url, headers_dict)` tuples instead of plain URL strings when each request needs its own headers:

```python
requests = (
    (f"https://cdn.example.com/chunk/{i}", {"Range": f"bytes={i*1024}-{(i+1)*1024-1}"})
    for i in range(50)
)
for response in lazynet.get(requests):
    print(len(response.bytes))
```

You can mix plain URLs and tuples freely:

```python
items = iter([
    "https://api.example.com/public",
    ("https://api.example.com/private", {"Authorization": "Bearer tok_123"}),
])
for response in lazynet.get(items):
    print(response.status)
```

### Header Merge Precedence

When both batch-level `headers` and per-request headers are provided, they are merged. Per-request headers override batch-level headers for the same key:

```python
requests = iter([
    ("https://api.example.com/resource", {"X-Key": "per-request-value"}),
])
# X-Batch is added to all requests; X-Key uses "per-request-value", not "batch-value"
responses = list(lazynet.get(requests, headers={"X-Batch": "yes", "X-Key": "batch-value"}))
```

## Client (Connection Pooling)

Use `Client` when making multiple batches of requests. It reuses connections and avoids ephemeral port exhaustion from `TIME_WAIT`:

```python
client = lazynet.Client()

for batch in batches:
    urls = (url for url in batch)
    for response in client.get(urls):
        print(response.status)
```

### Client Default Headers

Set headers once on the client. They apply to every request made through that client:

```python
client = lazynet.Client(default_headers={"User-Agent": "MyBot/1.0", "Accept": "application/json"})

for response in client.get(iter(urls)):
    print(response.json)
```

Override or extend defaults per-batch:

```python
# These headers merge with (and override) default_headers for this batch
for response in client.get(iter(urls), headers={"Accept": "text/plain"}):
    print(response.text)
```

Per-request headers work with `Client` too, and override both default and batch headers:

```python
client = lazynet.Client(default_headers={"Authorization": "Bearer default"})
requests = iter([
    ("https://api.example.com/as-admin", {"Authorization": "Bearer admin"}),
    "https://api.example.com/as-default",
])
for response in client.get(requests):
    print(response.status)
```

### Client Timeout

Set a custom timeout (in seconds) for all requests made through the client:

```python
client = lazynet.Client(timeout_secs=60)
```

## Binary Responses

Use `response.bytes` for raw binary data (images, protobuf, etc.):

```python
urls = (f"https://cdn.example.com/image/{i}.png" for i in range(10))
for response in lazynet.get(urls):
    with open(f"image_{response.request.split('/')[-1]}", "wb") as f:
        f.write(response.bytes)
```

## Response Headers

Access response headers from the server:

```python
for response in lazynet.get(iter(urls)):
    content_type = response.headers.get("content-type", "unknown")
    print(f"{response.status} {content_type}")
```

## Concurrency Control

Limit concurrency to avoid overwhelming a target server:

```python
# Sequential (1 at a time)
for response in lazynet.get(urls, concurrency_limit=1):
    ...

# Moderate
for response in lazynet.get(urls, concurrency_limit=50):
    ...

# High throughput (default is 1000)
for response in lazynet.get(urls, concurrency_limit=5000):
    ...
```
