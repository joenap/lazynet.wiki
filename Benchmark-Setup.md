# Benchmark Setup

Benchmarks require a local HTTP server on `localhost:8080`. nginx is recommended.

## macOS nginx setup

Config: `/opt/homebrew/etc/nginx/nginx.conf`

```nginx
worker_rlimit_nofile 65535;
events {
    worker_connections 16384;
}
```

```bash
nginx -t                        # Test config
brew services restart nginx     # Restart
tail -f /opt/homebrew/var/log/nginx/error.log
```
