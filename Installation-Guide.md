# Installation Guide

This guide covers all installation methods for the nginx-waf module.

## Prerequisites

- Nginx 1.18.0 or later (with dynamic module support)
- Linux-based operating system
- Root or sudo access

## Installation Methods

### 1. OBS Repository (Recommended)

The easiest way to install is from the openSUSE Build Service repository.

#### Ubuntu/Debian

```bash
# Add repository
echo "deb http://download.opensuse.org/repositories/home:/rumenx/xUbuntu_24.04/ /" | sudo tee /etc/apt/sources.list.d/nginx-waf.list

# Add GPG key
curl -fsSL https://download.opensuse.org/repositories/home:/rumenx/xUbuntu_24.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/nginx-waf.gpg > /dev/null

# Install
sudo apt update
sudo apt install nginx-waf
```

**Available distributions:**
- Ubuntu 22.04 (Jammy): `xUbuntu_22.04`
- Ubuntu 24.04 (Noble): `xUbuntu_24.04`
- Ubuntu 24.10 (Plucky): `xUbuntu_24.10`
- Debian 12 (Bookworm): `Debian_12`

#### Fedora/RHEL

```bash
# Add repository
sudo dnf config-manager --add-repo https://download.opensuse.org/repositories/home:/rumenx/Fedora_41/home:rumenx.repo

# Install
sudo dnf install nginx-waf
```

### 2. Binary Release

Download pre-built binaries from GitHub Releases.

```bash
# Download latest release
curl -LO https://github.com/RumenDamyanov/nginx-waf/releases/latest/download/nginx-waf_latest_nginx1.27.0_noble_amd64.tar.gz

# Extract
tar xzf nginx-waf_*.tar.gz

# Install
sudo ./install.sh
```

The install script will:
1. Detect your module directory (`/usr/lib/nginx/modules` or `/usr/lib64/nginx/modules`)
2. Copy the module file
3. Create `/etc/nginx/waf-lists` directory
4. Copy example lists

### 3. Build from Source

See [Building from Source](Building-from-Source) for detailed instructions.

```bash
# Quick build
git clone https://github.com/RumenDamyanov/nginx-waf.git
cd nginx-waf

# Download nginx source
wget https://nginx.org/download/nginx-1.27.0.tar.gz
tar xzf nginx-1.27.0.tar.gz
cd nginx-1.27.0

# Configure and build
./configure --add-dynamic-module=../src --with-compat
make modules

# Install
sudo cp objs/ngx_http_waf_module.so /usr/lib/nginx/modules/
```

## Post-Installation

### 1. Load the Module

Add to the top of `/etc/nginx/nginx.conf` (before the `http` block):

```nginx
load_module modules/ngx_http_waf_module.so;
```

### 2. Create Lists Directory

```bash
sudo mkdir -p /etc/nginx/waf-lists
```

### 3. Create a Test List

```bash
sudo tee /etc/nginx/waf-lists/test.txt << 'EOF'
# Test list
# Add IPs to block here
192.0.2.1
203.0.113.0/24
EOF
```

### 4. Configure WAF

Add to your server block:

```nginx
http {
    waf_list test /etc/nginx/waf-lists/test.txt;
    
    server {
        listen 80;
        
        waf on;
        waf_mode blacklist;
        waf_enable_lists all;
        
        location / {
            root /var/www/html;
        }
    }
}
```

### 5. Test and Reload

```bash
# Test configuration
sudo nginx -t

# Reload nginx
sudo systemctl reload nginx
```

## Verify Installation

### Check Module is Loaded

```bash
nginx -V 2>&1 | grep -o 'modules-path=[^ ]*'
ls -la /usr/lib/nginx/modules/ngx_http_waf_module.so
```

### Check Configuration

```bash
nginx -T 2>/dev/null | grep -E '^(load_module|waf)'
```

### Test Blocking

```bash
# Check your IP
curl -s ifconfig.me

# Add your IP to the list (temporarily)
echo "YOUR_IP" | sudo tee -a /etc/nginx/waf-lists/test.txt
sudo systemctl reload nginx

# Test (should return 403)
curl -I http://localhost/

# Remove your IP from the list
sudo sed -i '/YOUR_IP/d' /etc/nginx/waf-lists/test.txt
sudo systemctl reload nginx
```

## Uninstallation

### From Package

```bash
# Ubuntu/Debian
sudo apt remove nginx-waf

# Fedora/RHEL
sudo dnf remove nginx-waf
```

### Manual Installation

```bash
# Remove module
sudo rm /usr/lib/nginx/modules/ngx_http_waf_module.so

# Remove load_module line from nginx.conf
sudo sed -i '/ngx_http_waf_module/d' /etc/nginx/nginx.conf

# Optionally remove lists
sudo rm -rf /etc/nginx/waf-lists
```

## Troubleshooting

### Module Not Found

```
nginx: [emerg] dlopen() "modules/ngx_http_waf_module.so" failed
```

**Solution:** Check the module path. Try using absolute path:

```nginx
load_module /usr/lib/nginx/modules/ngx_http_waf_module.so;
```

### Incompatible Module

```
nginx: [emerg] module is not binary compatible
```

**Solution:** The module was built for a different nginx version. Rebuild from source or download the correct binary.

### Permission Denied

```
nginx: [emerg] open() "/etc/nginx/waf-lists/test.txt" failed (13: Permission denied)
```

**Solution:** Fix file permissions:

```bash
sudo chown root:root /etc/nginx/waf-lists/*.txt
sudo chmod 644 /etc/nginx/waf-lists/*.txt
```

## Next Steps

- [Basic Configuration](Basic-Configuration) - Get started with simple setups
- [Configuration Reference](Configuration-Reference) - Complete directive documentation
- [IP List Management](IP-List-Management) - Managing your IP lists
