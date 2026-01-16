# Development Setup

This guide covers setting up a development environment for nginx-waf.

## Prerequisites

### Required Tools

```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    git \
    wget \
    curl \
    nginx

# Fedora/RHEL
sudo dnf install -y \
    gcc \
    make \
    git \
    wget \
    curl \
    nginx
```

### Optional Tools

```bash
# For testing
sudo apt-get install -y curl apache2-utils

# For debugging
sudo apt-get install -y gdb valgrind

# For documentation
sudo apt-get install -y pandoc
```

## Getting the Source

```bash
# Clone the repository
git clone https://github.com/RumenDamyanov/nginx-waf.git
cd nginx-waf

# Check structure
ls -la
# src/           - Module source code
# vendor/        - Vendored nginx headers
# conf/          - Example configurations
# lists/         - Example IP lists
# debian/        - Debian packaging
# scripts/       - Build scripts
```

## Build Methods

### Method 1: Quick Build (Vendored Headers)

Fastest method using pre-vendored headers:

```bash
cd nginx-waf

# Build with vendored headers
gcc -shared -fPIC -o ngx_http_waf_module.so \
    -I vendor/nginx-1.27.0/src/core \
    -I vendor/nginx-1.27.0/src/event \
    -I vendor/nginx-1.27.0/src/http \
    -I vendor/nginx-1.27.0/src/os/unix \
    -I vendor/nginx-1.27.0/objs \
    src/ngx_http_waf_module.c

# Check output
file ngx_http_waf_module.so
```

### Method 2: nginx Configure (Recommended)

Uses nginx's build system:

```bash
# Download nginx source
NGINX_VERSION=1.27.0
wget https://nginx.org/download/nginx-$NGINX_VERSION.tar.gz
tar xzf nginx-$NGINX_VERSION.tar.gz
cd nginx-$NGINX_VERSION

# Configure with module
./configure --add-dynamic-module=../src --with-compat

# Build module only
make modules

# Module is in objs/
ls -la objs/ngx_http_waf_module.so
```

### Method 3: Docker Build (macOS Users)

Build Linux module from macOS:

```bash
docker run --rm -v "$PWD":/workspace -w /workspace ubuntu:24.04 bash -c "
    apt-get update && apt-get install -y build-essential wget
    wget https://nginx.org/download/nginx-1.27.0.tar.gz
    tar xzf nginx-1.27.0.tar.gz
    cd nginx-1.27.0
    ./configure --add-dynamic-module=../src --with-compat
    make modules
    cp objs/ngx_http_waf_module.so ../
"
```

## Development Workflow

### Edit-Build-Test Cycle

```bash
# 1. Edit source
vim src/ngx_http_waf_module.c

# 2. Rebuild
cd nginx-1.27.0
make modules

# 3. Install
sudo cp objs/ngx_http_waf_module.so /usr/lib/nginx/modules/

# 4. Test config
sudo nginx -t

# 5. Reload
sudo systemctl reload nginx

# 6. Verify
curl -I http://localhost/
```

### Quick Rebuild Script

```bash
#!/bin/bash
# dev-rebuild.sh

set -e

NGINX_DIR="nginx-1.27.0"
MODULE_DIR="/usr/lib/nginx/modules"

echo "Building module..."
cd "$NGINX_DIR"
make modules

echo "Installing..."
sudo cp objs/ngx_http_waf_module.so "$MODULE_DIR/"

echo "Testing config..."
sudo nginx -t

echo "Reloading..."
sudo systemctl reload nginx

echo "Done!"
```

## Test Environment

### Test nginx Configuration

```nginx
# /etc/nginx/test-waf.conf
load_module modules/ngx_http_waf_module.so;

events {
    worker_connections 64;
}

http {
    # Test lists
    waf_list test_blocked /tmp/test-blocked.txt;
    waf_list test_trusted /tmp/test-trusted.txt;
    
    server {
        listen 8080;
        
        # Blacklist test
        location /blacklist {
            waf on;
            waf_mode blacklist;
            waf_enable_lists test_blocked;
            return 200 "blacklist OK\n";
        }
        
        # Whitelist test
        location /whitelist {
            waf on;
            waf_mode whitelist;
            waf_enable_lists test_trusted;
            return 200 "whitelist OK\n";
        }
        
        # Disabled test
        location /disabled {
            waf off;
            return 200 "disabled OK\n";
        }
        
        # Default
        location / {
            return 200 "default OK\n";
        }
    }
}
```

### Test Lists

```bash
# Create test blocked list
echo "192.0.2.1" > /tmp/test-blocked.txt

# Create test trusted list  
echo "127.0.0.1" > /tmp/test-trusted.txt
echo "::1" >> /tmp/test-trusted.txt
```

### Run Test Server

```bash
# Stop system nginx
sudo systemctl stop nginx

# Run test instance
sudo nginx -c /etc/nginx/test-waf.conf

# Test endpoints
curl http://localhost:8080/
curl http://localhost:8080/blacklist
curl http://localhost:8080/whitelist
curl http://localhost:8080/disabled

# Stop test instance
sudo nginx -s stop

# Restart system nginx
sudo systemctl start nginx
```

## Debugging

### GDB Debugging

```bash
# Build with debug symbols
cd nginx-1.27.0
CFLAGS="-g -O0" ./configure --add-dynamic-module=../src --with-compat --with-debug
make modules

# Install debug build
sudo cp objs/ngx_http_waf_module.so /usr/lib/nginx/modules/

# Attach to worker
sudo gdb -p $(pgrep -f "nginx: worker")

# Set breakpoints
(gdb) break ngx_http_waf_handler
(gdb) continue
```

### Valgrind Memory Check

```bash
# Run nginx under valgrind (single process mode)
sudo valgrind --leak-check=full \
    nginx -g "daemon off; master_process off;" \
    -c /etc/nginx/test-waf.conf
```

### Debug Logging

```nginx
error_log /var/log/nginx/debug.log debug;
```

## Code Style

### nginx Conventions

```c
// Function naming
static ngx_int_t
ngx_http_waf_handler(ngx_http_request_t *r)
{
    // ...
}

// Variable declarations at top
ngx_http_waf_loc_conf_t  *wlcf;
ngx_int_t                 rc;

// 4-space indentation
if (condition) {
    statement;
}

// Nginx types
ngx_str_t      name;
ngx_array_t   *list;
ngx_uint_t     i;
```

### Memory Management

Always use nginx pools:

```c
// ✅ Correct
ptr = ngx_palloc(cf->pool, size);
str = ngx_pstrdup(cf->pool, &src);

// ❌ Wrong
ptr = malloc(size);  // Never use malloc
```

### Error Handling

```c
// Check all allocations
ptr = ngx_palloc(pool, size);
if (ptr == NULL) {
    return NGX_ERROR;
}

// Log errors appropriately
ngx_log_error(NGX_LOG_ERR, log, 0,
              "waf: failed to parse IP \"%V\"", &value);
```

## Testing Changes

### Manual Testing

```bash
# Test blacklist
echo "YOUR_IP" >> /tmp/test-blocked.txt
curl -I http://localhost:8080/blacklist
# Should return 403

# Test whitelist  
echo "YOUR_IP" >> /tmp/test-trusted.txt
curl -I http://localhost:8080/whitelist
# Should return 200
```

### Automated Tests

```bash
#!/bin/bash
# run-tests.sh

set -e

BASE_URL="http://localhost:8080"

# Test 1: Default endpoint
echo -n "Test 1 (default): "
RESP=$(curl -s -o /dev/null -w "%{http_code}" "$BASE_URL/")
[[ "$RESP" == "200" ]] && echo "PASS" || echo "FAIL (got $RESP)"

# Test 2: Blacklist blocks listed IP
echo -n "Test 2 (blacklist block): "
echo "127.0.0.1" > /tmp/test-blocked.txt
sudo nginx -s reload
sleep 1
RESP=$(curl -s -o /dev/null -w "%{http_code}" "$BASE_URL/blacklist")
[[ "$RESP" == "403" ]] && echo "PASS" || echo "FAIL (got $RESP)"

# Test 3: Whitelist allows listed IP
echo -n "Test 3 (whitelist allow): "
echo "127.0.0.1" > /tmp/test-trusted.txt
sudo nginx -s reload
sleep 1
RESP=$(curl -s -o /dev/null -w "%{http_code}" "$BASE_URL/whitelist")
[[ "$RESP" == "200" ]] && echo "PASS" || echo "FAIL (got $RESP)"

echo ""
echo "Tests complete!"
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes with tests
4. Submit pull request

See [CONTRIBUTING.md](../CONTRIBUTING.md) for details.

## Next Steps

- [Building from Source](Building-from-Source) - Detailed build instructions
- [Testing Procedures](Testing-Procedures) - Comprehensive testing
- [Configuration Reference](Configuration-Reference) - All directives
