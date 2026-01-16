# Basic Configuration

This guide provides simple, copy-paste configurations to get started with nginx-waf quickly.

## Prerequisites

- nginx-waf module installed (see [Installation Guide](Installation-Guide))
- Module loaded in nginx.conf

```nginx
load_module modules/ngx_http_waf_module.so;
```

## Example 1: Block Known Bad IPs

The most common use case - blocking specific IP addresses.

### Step 1: Create IP List

```bash
sudo mkdir -p /etc/nginx/waf-lists
sudo tee /etc/nginx/waf-lists/blocked.txt << 'EOF'
# Blocked IPs - add malicious IPs here
# Single IPs
192.0.2.1
192.0.2.2

# IP ranges (CIDR)
203.0.113.0/24

# IPv6 (if needed)
2001:db8::1
EOF
```

### Step 2: Configure Nginx

```nginx
load_module modules/ngx_http_waf_module.so;

http {
    # Define the blocklist
    waf_list blocked /etc/nginx/waf-lists/blocked.txt;
    
    server {
        listen 80;
        server_name example.com;
        
        # Enable WAF
        waf on;
        waf_mode blacklist;
        waf_enable_lists all;
        
        location / {
            root /var/www/html;
            index index.html;
        }
    }
}
```

### Step 3: Test and Reload

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## Example 2: Admin Area Protection

Allow only trusted IPs to access admin areas.

### Step 1: Create Trusted IP List

```bash
sudo tee /etc/nginx/waf-lists/trusted.txt << 'EOF'
# Office IPs
198.51.100.10
198.51.100.11

# VPN range
10.8.0.0/24

# Home IP (update as needed)
# 203.0.113.50
EOF
```

### Step 2: Configure Nginx

```nginx
load_module modules/ngx_http_waf_module.so;

http {
    waf_list trusted /etc/nginx/waf-lists/trusted.txt;
    
    server {
        listen 80;
        server_name example.com;
        
        # Public site - no WAF restrictions
        location / {
            root /var/www/html;
        }
        
        # Admin - whitelist only
        location /admin {
            waf on;
            waf_mode whitelist;
            waf_enable_lists trusted;
            
            proxy_pass http://127.0.0.1:8080;
        }
        
        # API - also protected
        location /api/admin {
            waf on;
            waf_mode whitelist;
            waf_enable_lists trusted;
            
            proxy_pass http://127.0.0.1:8080;
        }
    }
}
```

## Example 3: Multiple Lists with Tags

Organize lists using tags for flexibility.

### Step 1: Create Multiple Lists

```bash
# Security threats
sudo tee /etc/nginx/waf-lists/attackers.txt << 'EOF'
# Known attackers
192.0.2.100
192.0.2.101
EOF

# Scanners and bots
sudo tee /etc/nginx/waf-lists/scanners.txt << 'EOF'
# Aggressive scanners
203.0.113.0/24
EOF

# Trusted office
sudo tee /etc/nginx/waf-lists/office.txt << 'EOF'
# Office network
198.51.100.0/24
EOF
```

### Step 2: Configure with Tags

```nginx
load_module modules/ngx_http_waf_module.so;

http {
    # Security lists (tag: security)
    waf_list attackers /etc/nginx/waf-lists/attackers.txt security;
    waf_list scanners /etc/nginx/waf-lists/scanners.txt security;
    
    # Trust lists (tag: trusted)
    waf_list office /etc/nginx/waf-lists/office.txt trusted;
    
    server {
        listen 80;
        server_name example.com;
        
        # Block all security threats site-wide
        waf on;
        waf_mode blacklist;
        waf_enable_lists tag:security;
        
        location / {
            root /var/www/html;
        }
        
        # Admin - whitelist trusted IPs
        location /admin {
            waf on;
            waf_mode whitelist;
            waf_enable_lists tag:trusted;
        }
    }
}
```

## Example 4: Multi-Site Configuration

Different policies for different virtual hosts.

```nginx
load_module modules/ngx_http_waf_module.so;

http {
    waf_list blocked /etc/nginx/waf-lists/blocked.txt;
    waf_list office /etc/nginx/waf-lists/office.txt;
    
    # Public marketing site - light protection
    server {
        listen 80;
        server_name www.example.com;
        
        waf on;
        waf_mode blacklist;
        waf_enable_lists blocked;
        
        location / {
            root /var/www/marketing;
        }
    }
    
    # Customer portal - stricter protection
    server {
        listen 80;
        server_name portal.example.com;
        
        waf on;
        waf_mode blacklist;
        waf_enable_lists blocked;
        
        location / {
            proxy_pass http://127.0.0.1:3000;
        }
        
        # Customer API - no extra restrictions
        location /api {
            proxy_pass http://127.0.0.1:3000;
        }
    }
    
    # Internal tools - whitelist only
    server {
        listen 80;
        server_name internal.example.com;
        
        waf on;
        waf_mode whitelist;
        waf_enable_lists office;
        
        location / {
            proxy_pass http://127.0.0.1:8080;
        }
    }
}
```

## Example 5: Disable WAF for Specific Paths

Some paths shouldn't have WAF protection (health checks, monitoring).

```nginx
load_module modules/ngx_http_waf_module.so;

http {
    waf_list blocked /etc/nginx/waf-lists/blocked.txt;
    
    server {
        listen 80;
        server_name example.com;
        
        # Enable WAF globally
        waf on;
        waf_mode blacklist;
        waf_enable_lists all;
        
        location / {
            root /var/www/html;
        }
        
        # Health check - disable WAF
        location /health {
            waf off;
            return 200 "OK";
        }
        
        # Monitoring endpoint - disable WAF
        location /nginx_status {
            waf off;
            stub_status on;
            allow 127.0.0.1;
            deny all;
        }
        
        # Webhook endpoint - might receive from various IPs
        location /webhook {
            waf off;
            proxy_pass http://127.0.0.1:9000;
        }
    }
}
```

## Testing Your Configuration

### Test Syntax

```bash
sudo nginx -t
```

### View Loaded Lists

Check the error log on startup:

```bash
sudo systemctl restart nginx
sudo tail -20 /var/log/nginx/error.log | grep waf
```

### Test Blocking

```bash
# From a blocked IP (or add your IP temporarily)
curl -I http://example.com/

# Expected: HTTP/1.1 403 Forbidden
```

### Monitor Blocks

```bash
# Watch for WAF blocks
sudo tail -f /var/log/nginx/error.log | grep waf
```

## Common Mistakes

### 1. Missing `waf_enable_lists`

```nginx
# ❌ Wrong - lists defined but not enabled
waf on;
waf_mode blacklist;
# No waf_enable_lists!

# ✅ Correct
waf on;
waf_mode blacklist;
waf_enable_lists all;
```

### 2. List Defined in Wrong Context

```nginx
# ❌ Wrong - waf_list in server context
server {
    waf_list blocked /path/to/list.txt;  # Error!
}

# ✅ Correct - waf_list in http context
http {
    waf_list blocked /path/to/list.txt;
    
    server {
        waf_enable_lists blocked;
    }
}
```

### 3. Wrong Mode for Use Case

```nginx
# ❌ Wrong - blacklist for admin protection
location /admin {
    waf on;
    waf_mode blacklist;    # Anyone not in list can access!
    waf_enable_lists office;
}

# ✅ Correct - whitelist for admin protection
location /admin {
    waf on;
    waf_mode whitelist;    # Only listed IPs can access
    waf_enable_lists office;
}
```

## Next Steps

- [Configuration Reference](Configuration-Reference) - Complete directive documentation
- [IP List Management](IP-List-Management) - Managing your IP lists
- [Tag-Based Filtering](Tag-Based-Filtering) - Advanced list organization
- [Troubleshooting Guide](Troubleshooting-Guide) - Common issues and solutions
