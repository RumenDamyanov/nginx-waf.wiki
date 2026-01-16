# nginx-waf Wiki

Welcome to the nginx-waf documentation wiki! This collection of articles provides comprehensive guides for installing, configuring, and using the nginx-waf module.

> ⚠️ **EXPERIMENTAL**: This module is in early development. APIs and configuration may change.

## Quick Navigation

### Getting Started

- [Installation Guide](Installation-Guide) - Complete step-by-step installation process
- [Basic Configuration](Basic-Configuration) - Simple setup to get started quickly
- [Module Loading](Module-Loading) - How to properly load the module in Nginx

### Configuration Guides  

- [Configuration Reference](Configuration-Reference) - Complete directive documentation
- [Context Hierarchy](Context-Hierarchy) - Understanding http/server/location contexts
- [IP List Management](IP-List-Management) - Creating and managing IP lists

### Real-World Examples

- [Blacklist Mode](Blacklist-Mode) - Block specific IPs, allow others
- [Whitelist Mode](Whitelist-Mode) - Allow only specific IPs
- [Tag-Based Filtering](Tag-Based-Filtering) - Organize lists with tags
- [Multi-Site Configuration](Multi-Site-Configuration) - Different policies per virtual host

### Troubleshooting & Maintenance

- [Troubleshooting Guide](Troubleshooting-Guide) - Common issues and solutions
- [Performance Tuning](Performance-Tuning) - Optimizing for large IP lists
- [Monitoring & Logging](Monitoring-Logging) - Tracking blocked requests

### Development & Contributing

- [Building from Source](Building-from-Source) - Detailed build instructions
- [Development Setup](Development-Setup) - Setting up development environment
- [Testing Procedures](Testing-Procedures) - How to test your changes

## Module Overview

The nginx-waf module is a dynamic Nginx module that provides IP/CIDR-based access control. Key features include:

- **Named IP Lists**: Define multiple lists with descriptive names
- **Tag Organization**: Group lists by tags for flexible activation
- **Blacklist/Whitelist Modes**: Choose blocking or allow-only strategies
- **IPv4/IPv6 Support**: Full support for both protocols with CIDR ranges
- **Context Hierarchy**: Configure at http, server, or location level
- **Fast Lookups**: Radix tree-based O(1) IP matching

## Quick Start

### 1. Install the Module

**From OBS Repository (Recommended):**

```bash
# Ubuntu/Debian
echo "deb http://download.opensuse.org/repositories/home:/rumenx/xUbuntu_24.04/ /" | sudo tee /etc/apt/sources.list.d/nginx-waf.list
curl -fsSL https://download.opensuse.org/repositories/home:/rumenx/xUbuntu_24.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/nginx-waf.gpg > /dev/null
sudo apt update && sudo apt install nginx-waf
```

See the [Installation Guide](Installation-Guide) for other distributions.

### 2. Create an IP List

Create `/etc/nginx/waf-lists/blocked-ips.txt`:

```
# Known bad actors
192.0.2.1
192.0.2.0/24
203.0.113.0/24

# Suspicious ranges
198.51.100.0/24

# IPv6
2001:db8::/32
```

### 3. Configure Nginx

Add to your `nginx.conf`:

```nginx
load_module modules/ngx_http_waf_module.so;

http {
    # Define IP lists at http level
    waf_list blocked /etc/nginx/waf-lists/blocked-ips.txt;
    
    server {
        listen 80;
        server_name example.com;
        
        # Enable WAF with blacklist mode
        waf on;
        waf_mode blacklist;
        waf_enable_lists all;
        
        location / {
            root /var/www/html;
        }
        
        # Disable WAF for health checks
        location /health {
            waf off;
        }
    }
}
```

### 4. Reload Nginx

```bash
sudo nginx -t && sudo systemctl reload nginx
```

That's it! Requests from IPs in your list will now be blocked.

## Core Concepts

### IP Lists

IP lists are text files containing IPv4/IPv6 addresses and CIDR ranges:

```
# Comments start with #
192.0.2.1           # Single IPv4
10.0.0.0/8          # IPv4 CIDR range
2001:db8::1         # Single IPv6
2001:db8::/32       # IPv6 CIDR range
```

### Modes

| Mode | Behavior |
|------|----------|
| `blacklist` | Block matched IPs, allow all others |
| `whitelist` | Allow only matched IPs, block all others |

### Tags

Tags allow grouping lists for flexible activation:

```nginx
# Define lists with tags
waf_list cloudflare /etc/nginx/lists/cf.txt cloudflare,cdn;
waf_list fastly /etc/nginx/lists/fastly.txt fastly,cdn;

# Enable all lists tagged 'cdn'
waf_enable_lists tag:cdn;
```

## Architecture

```
┌─────────────────────────────────────────────────┐
│           ngx_http_waf_module.so                │
│    (Pure C, nginx dynamic module)               │
├─────────────────────────────────────────────────┤
│  • Named IP lists with tags                     │
│  • Blacklist / Whitelist modes                  │
│  • IPv4 + IPv6 with CIDR                        │
│  • Per-context configuration                    │
│  • Radix tree-based O(1) lookups                │
└─────────────────────────────────────────────────┘
```

## Getting Help

- **Issues**: Report bugs on [GitHub Issues](https://github.com/RumenDamyanov/nginx-waf/issues)
- **Discussions**: Join conversations on [GitHub Discussions](https://github.com/RumenDamyanov/nginx-waf/discussions)
- **Security**: See [Security Policy](https://github.com/RumenDamyanov/nginx-waf/blob/main/SECURITY.md) for vulnerability reporting
- **Contributing**: Read [Contributing Guide](https://github.com/RumenDamyanov/nginx-waf/blob/main/CONTRIBUTING.md) to get involved

---

*This wiki is maintained internally and published to the GitHub wiki. For the latest updates, always check the GitHub repository.*

