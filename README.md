# Nginx Local HTTPS Reverse Proxy

A comprehensive Nginx configuration for managing multiple local web services with HTTPS termination using custom `.local` domains. Perfect for developers running multiple services locally who want clean, memorable URLs with proper SSL.

![Nginx](https://img.shields.io/badge/Nginx-1.x+-green?logo=nginx)
![Platform](https://img.shields.io/badge/Platform-Windows-blue?logo=windows)
![License](https://img.shields.io/badge/License-MIT-yellow)

## What This Achieves

Instead of accessing your local services with URLs like:
- `http://localhost:3000`
- `http://localhost:5678`
- `http://192.168.1.1:80`
- `http://192.168.1.1:8069`

You can use clean, memorable URLs with proper HTTPS:
- `https://website.local`
- `https://n8n.local`
- `https://router.local`
- `https://odoo.local`

### Benefits

- [🔒] **Full HTTPS Support** - SSL/TLS for all local services... Even Rounters!!
- [🏷️] **Custom Domains** - Use descriptive `.local` domains instead of ports
- [🔄] **Reverse Proxy** - Route multiple services through a single Nginx instance
- [🌐] **WebSocket Support** - Properly configured for real-time applications (n8n, OpenWebUI)
- [⚡] **HTTP/2** - Modern protocol support for better performance
- [🔀] **HTTP→HTTPS Redirects** - Automatic redirection to secure connections
- [🛡️] **Browser Trusted** - No more "Your connection is not private" warnings

## Supported Services

| Service | Domain | Backend Port | Features |
|---------|--------|--------------|----------|
| Odoo | `odoo.local` | 8069 | Basic proxy |
| OpenWebUI/Chat | `chat.local` | 8081 | WebSocket + extended timeouts |
| Website | `website.local` | 3000 | HTTP/2 + extended timeouts |
| AI/Ollama | `ai.local` | 11434 | HTTP/2 + extended timeouts |
| n8n | `n8n.local` | 5678 | WebSocket + extended timeouts |
| Router | `router.local` | 192.168.1.1:80 | Basic proxy |

## Prerequisites

- Windows 10/11
- Administrator privileges (for Nginx and certificate installation)

## Installation Guide

### Step 1: Install Nginx on Windows

#### Using Chocolatey (Recommended)

```powershell
# Install Chocolatey if not already installed
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# Install Nginx
choco install nginx
```

#### Manual Installation

1. Download the latest stable Nginx version from [nginx.org/en/download.html](http://nginx.org/en/download.html)
2. Extract to `C:\nginx`
3. Add `C:\nginx` to your system PATH

### Step 2: Create Local SSL Certificates with mkcert

**mkcert** is the tool you're looking for! It creates locally-trusted development certificates that work perfectly with `.local` domains.

#### Install mkcert

```powershell
# Using Chocolatey
choco install mkcert

# Or using Scoop
scoop bucket add extras
scoop install mkcert
```

#### Generate Certificates

First, install the local CA (Certificate Authority):

```powershell
mkcert -install
```

Then generate certificates for each of your domains:

```powershell
# Create a directory for certificates
mkdir C:\certs
cd C:\certs

# Generate certificates for each service
mkcert odoo.local
mkcert chat.local
mkcert website.local
mkcert ai.local
mkcert n8n.local
mkcert router.local
```

This creates two files per domain:
- `odoo.local.pem` (certificate)
- `odoo.local-key.pem` (private key)

### Step 3: Configure Nginx

1. Copy `nginx.conf` to your Nginx configuration directory:
   - Chocolatey install: `C:\nginx\conf\nginx.conf`
   - Manual install: `C:\nginx\conf\nginx.conf`

2. Update the certificate paths if you used a different location than `C:/certs/`

3. Test the configuration:

```powershell
nginx -t
```

4. If the test is successful, start Nginx:

```powershell
nginx
```

### Step 4: Configure DNS (Optional)

For `.local` domains to work on your machine, Windows should resolve them automatically. If they don't, you can add entries to your hosts file:

1. Open Notepad as Administrator
2. Open `C:\Windows\System32\drivers\etc\hosts`
3. Add these lines:

```
127.0.0.1  odoo.local
127.0.0.1  chat.local
127.0.0.1  website.local
127.0.0.1  ai.local
127.0.0.1  n8n.local
192.168.1.1  router.local
```

## Managing Nginx

```powershell
# Test configuration
nginx -t

# Start Nginx
nginx

# Stop Nginx
nginx -s stop

# Reload configuration (no downtime)
nginx -s reload

# Restart Nginx
nginx -s quit
nginx
```

## Adding a New Service

### 1. Generate SSL Certificate

```powershell
cd C:\certs
mkcert newservice.local
```

### 2. Add Server Block to nginx.conf

```nginx
server {
    listen 443 ssl http2;
    server_name newservice.local;

    ssl_certificate     C:/certs/newservice.local.pem;
    ssl_certificate_key C:/certs/newservice.local-key.pem;

    location / {
        proxy_pass http://127.0.0.1:YOUR_PORT;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    error_page 500 502 503 504 /502.html;
    location = /502.html {
        root html;
    }
}
```

### 3. Add HTTP to HTTPS Redirect

Add `newservice.local` to the redirect server block (line 247 in the config):

```nginx
server {
    listen 80;
    server_name odoo.local website.local n8n.local router.local ai.local chat.local newservice.local;

    return 301 https://$host$request_uri;
}
```

### 4. Reload Nginx

```powershell
nginx -t
nginx -s reload
```

### For WebSocket Services (like n8n, OpenWebUI)

Add these headers:

```nginx
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";

# Extended timeouts
proxy_read_timeout 600;
proxy_connect_timeout 60;
proxy_send_timeout 600;
send_timeout 600;
```

## Troubleshooting

### Port 80/443 Already in Use

```powershell
# Find what's using the ports
netstat -ano | findstr :80
netstat -ano | findstr :443

# Kill the process if needed (replace PID)
taskkill /PID <PID> /F
```

Common conflicts on Windows:
- IIS (World Wide Web Publishing Service)
- Skype (sometimes uses port 80)
- VMware Workstation

### Certificate Errors

If you see "Your connection is not private":

1. Make sure you ran `mkcert -install`
2. Clear your browser cache
3. Restart the browser

### Nginx Won't Start

```powershell
# Check error log
type C:\nginx\logs\error.log

# Common issues:
# - Syntax errors in nginx.conf
# - Certificate files not found
# - Ports already in use
```

### Service Not Accessible

1. Make sure the backend service is running
2. Check the port number in nginx.conf matches your service
3. Verify firewall isn't blocking the connection

## Configuration Patterns

### Basic Proxy (Odoo, Router)
Standard reverse proxy with headers forwarding.

### WebSocket Support (n8n, OpenWebUI)
Includes `Upgrade` and `Connection` headers with 600-second timeouts for long-lived connections.

### HTTP/2 + Extended Timeouts (Website, AI)
Modern HTTP/2 protocol with 300-second timeouts for slower operations.

## Security Notes

- This configuration is designed for **local development only**
- Do not expose these ports to the internet
- Certificates generated by mkcert are **not trusted** by external systems
- Consider using a firewall to restrict access to your local network

## License

MIT License - feel free to use this configuration for your own local development setup.

## Contributing

Feel free to submit issues and pull requests for improvements or additional service templates.

---

**Made with ❤️ for local developers**
