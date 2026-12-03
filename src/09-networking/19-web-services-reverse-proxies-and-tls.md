# Web services, reverse proxies and TLS

LFCS lists "configure a reverse proxy" and "configure the system to serve web content" under Operations and Deployment. RHCE expects you to deploy these with Ansible. Either way you need to be able to stand up Apache or nginx, give it a certificate, and prove it works.

## Concepts

| Term | Meaning |
| --- | --- |
| **Virtual host / server block** | several sites on one IP, chosen by the `Host:` header |
| **DocumentRoot / root** | the directory served |
| **Reverse proxy** | a server that accepts requests and forwards them to a backend |
| **Forward proxy** | a server clients route their outbound traffic through |
| **Upstream** | the backend a reverse proxy forwards to |
| **TLS** | the encryption layer under HTTPS |
| **Certificate** | a public key plus identity, signed by a CA |
| **CSR** | certificate signing request — what you send to the CA |
| **SNI** | the client names the host during the handshake, so one IP can serve many TLS sites |
| **Chain / intermediate** | the CA certificates between yours and the root |

**A reverse proxy sits in front of your application; a forward proxy sits in front of your users.** The words are symmetrical and the confusion is constant.

## Apache

|  | RHEL family | Debian/Ubuntu |
| --- | --- | --- |
| Package | `httpd` | `apache2` |
| **Service** | **`httpd`** | **`apache2`** |
| Main config | `/etc/httpd/conf/httpd.conf` | `/etc/apache2/apache2.conf` |
| Site config | `/etc/httpd/conf.d/*.conf` | `/etc/apache2/sites-available/*.conf` |
| Enable a site | drop the file in `conf.d` | **`a2ensite`** |
| Enable a module | `/etc/httpd/conf.modules.d/` | **`a2enmod`** |
| Default root | `/var/www/html` | `/var/www/html` |
| Runs as | `apache` | `www-data` |
| Syntax check | `apachectl configtest` | `apache2ctl configtest` |
| Logs | `/var/log/httpd/` | `/var/log/apache2/` |

```bash
# --- RHEL ---
sudo dnf install -y httpd
sudo systemctl enable --now httpd
sudo firewall-cmd --permanent --add-service={http,https} && sudo firewall-cmd --reload

# --- Debian/Ubuntu ---
sudo apt install -y apache2
sudo systemctl enable --now apache2
sudo ufw allow 'Apache Full'

curl -sS -o /dev/null -w '%{http_code}\n' http://localhost/
#   403 or 200
```

A virtual host:

```apache
# RHEL: /etc/httpd/conf.d/site.conf
# Debian: /etc/apache2/sites-available/site.conf, then a2ensite site
<VirtualHost *:80>
    ServerName www.example.com
    ServerAlias example.com
    DocumentRoot /var/www/example
    ErrorLog  /var/log/httpd/example-error.log
    CustomLog /var/log/httpd/example-access.log combined

    <Directory /var/www/example>
        Require all granted
        Options -Indexes +FollowSymLinks
        AllowOverride None
    </Directory>
</VirtualHost>
```

```bash
sudo mkdir -p /var/www/example
echo '<h1>it works</h1>' | sudo tee /var/www/example/index.html

# RHEL: SELinux context is MANDATORY for a non-default docroot
sudo semanage fcontext -a -t httpd_sys_content_t '/var/www/example(/.*)?'
sudo restorecon -Rv /var/www/example

sudo apachectl configtest        # Syntax OK
sudo systemctl reload httpd
curl -H 'Host: www.example.com' http://localhost/
```

**On RHEL, a `403 Forbidden` from a new docroot is almost always SELinux, not Apache.** Check with `ls -Z` and `sudo ausearch -m avc -ts recent`.

A non-standard port needs SELinux too:

```bash
sudo semanage port -a -t http_port_t -p tcp 8080
sudo firewall-cmd --permanent --add-port=8080/tcp && sudo firewall-cmd --reload
```

## nginx

```bash
sudo dnf install -y nginx        # RHEL (in AppStream)
sudo apt install -y nginx        # Debian/Ubuntu
sudo systemctl enable --now nginx
```

|  | RHEL | Debian/Ubuntu |
| --- | --- | --- |
| Main config | `/etc/nginx/nginx.conf` | `/etc/nginx/nginx.conf` |
| Site config | `/etc/nginx/conf.d/*.conf` | `/etc/nginx/sites-available/` + symlink into `sites-enabled/` |
| Runs as | `nginx` | `www-data` |
| Syntax check | `nginx -t` | `nginx -t` |

```nginx
# /etc/nginx/conf.d/example.conf
server {
    listen 80;
    listen [::]:80;
    server_name www.example.com example.com;
    root /usr/share/nginx/html;
    index index.html;

    access_log /var/log/nginx/example-access.log;
    error_log  /var/log/nginx/example-error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
sudo nginx -t                    # ALWAYS before reload
sudo systemctl reload nginx
```

## Reverse proxy

The common pattern: an application listening on `127.0.0.1:3000`, with nginx or Apache in front handling TLS, logging and static files.

```nginx
# nginx
server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }

    location /static/ {
        alias /var/www/app/static/;
        expires 7d;
    }
}

# Load balancing several backends
upstream backend {
    least_conn;
    server 10.0.0.11:3000;
    server 10.0.0.12:3000;
    server 10.0.0.13:3000 backup;
}
```

```apache
# Apache - needs proxy modules
# RHEL: already built in.  Debian: sudo a2enmod proxy proxy_http headers
<VirtualHost *:80>
    ServerName app.example.com
    ProxyPreserveHost On
    ProxyPass        / http://127.0.0.1:3000/
    ProxyPassReverse / http://127.0.0.1:3000/
    RequestHeader set X-Forwarded-Proto "http"
</VirtualHost>
```

**On RHEL, SELinux blocks outbound connections from the web server by default:**

```bash
sudo setsebool -P httpd_can_network_connect on
# Or, more narrowly, if proxying to a database:
sudo setsebool -P httpd_can_network_connect_db on
```

Without this, the proxy returns `503 Service Unavailable` and the error log says "Permission denied" — with no mention of SELinux. It is one of the most-missed items on the exam.

**`proxy_set_header Host $host`** matters because without it the backend sees `Host: 127.0.0.1` and generates wrong redirect URLs.

## TLS certificates

```bash
# A self-signed certificate, for a lab
sudo openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout /etc/pki/tls/private/example.key \
  -out   /etc/pki/tls/certs/example.crt \
  -subj "/CN=www.example.com" \
  -addext "subjectAltName=DNS:www.example.com,DNS:example.com"

sudo chmod 600 /etc/pki/tls/private/example.key
```

**Modern browsers require `subjectAltName`.** A certificate with only a `CN` is rejected outright, so never omit `-addext subjectAltName=...`.

| Path | RHEL | Debian/Ubuntu |
| --- | --- | --- |
| Certificates | `/etc/pki/tls/certs/` | `/etc/ssl/certs/` |
| Private keys | `/etc/pki/tls/private/` | `/etc/ssl/private/` |
| CA bundle | `/etc/pki/tls/certs/ca-bundle.crt` | `/etc/ssl/certs/ca-certificates.crt` |
| Add a CA | `/etc/pki/ca-trust/source/anchors/` + `update-ca-trust` | `/usr/local/share/ca-certificates/` + `update-ca-certificates` |

```bash
# A real certificate: CSR -> CA -> install
openssl req -new -newkey rsa:2048 -nodes \
  -keyout example.key -out example.csr \
  -subj "/C=GB/ST=London/O=Example Ltd/CN=www.example.com"
openssl req -in example.csr -noout -text      # check before sending

# Let's Encrypt, the usual answer in production
sudo dnf install -y certbot python3-certbot-nginx     # RHEL (EPEL)
sudo apt install -y certbot python3-certbot-nginx     # Debian/Ubuntu
sudo certbot --nginx -d www.example.com -d example.com
sudo certbot renew --dry-run
systemctl list-timers | grep certbot
```

Inspecting certificates:

```bash
openssl x509 -in example.crt -noout -text
openssl x509 -in example.crt -noout -dates           # validity window
openssl x509 -in example.crt -noout -subject -issuer
openssl x509 -in example.crt -noout -ext subjectAltName

# Does the key match the certificate? These two must be IDENTICAL
openssl x509 -noout -modulus -in example.crt | openssl md5
openssl rsa  -noout -modulus -in example.key | openssl md5

# Check a live server
openssl s_client -connect example.com:443 -servername example.com </dev/null
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -dates -subject
echo | openssl s_client -connect example.com:443 -showcerts 2>/dev/null | grep -c 'BEGIN CERT'
```

**A mismatched key and certificate is a common deployment failure**, and the modulus comparison above is the definitive test. The service simply refuses to start, often with an opaque message.

Serving HTTPS:

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name www.example.com;

    ssl_certificate     /etc/pki/tls/certs/example.crt;      # cert + intermediates
    ssl_certificate_key /etc/pki/tls/private/example.key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;

    root /var/www/example;
}

server {
    listen 80;
    server_name www.example.com;
    return 301 https://$host$request_uri;
}
```

```apache
<VirtualHost *:443>
    ServerName www.example.com
    DocumentRoot /var/www/example
    SSLEngine on
    SSLCertificateFile    /etc/pki/tls/certs/example.crt
    SSLCertificateKeyFile /etc/pki/tls/private/example.key
    SSLProtocol -all +TLSv1.2 +TLSv1.3
</VirtualHost>
```

```bash
# RHEL needs mod_ssl installed separately
sudo dnf install -y mod_ssl
# Debian
sudo a2enmod ssl && sudo a2ensite default-ssl

sudo apachectl configtest && sudo systemctl reload httpd
```

**The `ssl_certificate` file must contain your certificate followed by the intermediates**, in that order. A certificate that works in `curl` on your machine but fails on a phone is nearly always a missing intermediate; `openssl s_client -showcerts` counts what the server actually sends.

## A complete worked task

"Serve `app.example.com` over HTTPS with a self-signed certificate, proxying to a local service on port 3000. RHEL with nginx."

```bash
# 1. Certificate
sudo openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout /etc/pki/tls/private/app.key -out /etc/pki/tls/certs/app.crt \
  -subj "/CN=app.example.com" -addext "subjectAltName=DNS:app.example.com"
sudo chmod 600 /etc/pki/tls/private/app.key

# 2. nginx site
sudo tee /etc/nginx/conf.d/app.conf >/dev/null <<'EOF'
server {
    listen 443 ssl;
    server_name app.example.com;
    ssl_certificate     /etc/pki/tls/certs/app.crt;
    ssl_certificate_key /etc/pki/tls/private/app.key;
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
server { listen 80; server_name app.example.com; return 301 https://$host$request_uri; }
EOF

# 3. SELinux - the step that is always forgotten
sudo setsebool -P httpd_can_network_connect on
sudo restorecon -Rv /etc/pki/tls/

# 4. Firewall
sudo firewall-cmd --permanent --add-service={http,https}
sudo firewall-cmd --reload

# 5. Start
sudo nginx -t && sudo systemctl enable --now nginx

# 6. Verify end to end
curl -k -H 'Host: app.example.com' https://localhost/
curl -ksS -o /dev/null -w '%{http_code}\n' https://localhost/ -H 'Host: app.example.com'
curl -I -H 'Host: app.example.com' http://localhost/     # expect 301
openssl s_client -connect localhost:443 -servername app.example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -dates
```

## Troubleshooting

```bash
sudo nginx -t                      # or apachectl configtest
sudo systemctl status nginx
sudo journalctl -u nginx -n 50
sudo tail -f /var/log/nginx/error.log
sudo ss -tulpn | grep -E ':80|:443'
sudo ausearch -m avc -ts recent    # SELinux denials  <- RHEL, check this early
sudo getsebool -a | grep httpd
curl -v http://localhost/
```

| Symptom | Cause |
| --- | --- |
| `403 Forbidden` | file permissions, or **SELinux context** on the docroot |
| `502 Bad Gateway` | the backend is down |
| `503` with "Permission denied" in the log | **SELinux `httpd_can_network_connect`** |
| Service will not start | port in use, or key/certificate mismatch |
| TLS works locally, fails on phones | missing intermediate certificates |
| `NET::ERR_CERT_COMMON_NAME_INVALID` | no `subjectAltName` |
| Wrong site served | virtual host order, or `server_name` does not match |
| Reachable locally, not remotely | firewall, or bound to `127.0.0.1` |

## Exam traps

1. **Forgetting SELinux file contexts** on a non-default document root.
2. **Forgetting `httpd_can_network_connect`** for a reverse proxy.
3. **Forgetting `semanage port`** for a non-standard port on RHEL.
4. **Not opening the firewall.**
5. **Omitting `subjectAltName`** from a self-signed certificate.
6. **Key and certificate do not match.**
7. **Forgetting `a2ensite` / `a2enmod`** on Debian.
8. **Wrong service name** — `httpd` versus `apache2`.
9. **Reloading without `nginx -t` / `configtest`** and taking the site down.
