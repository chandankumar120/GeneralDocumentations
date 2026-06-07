# Local Web Development

---

# Laravel Valet

## Install Valet

```bash
composer global require laravel/valet
```

Check Composer bin path:

```bash
composer global config bin-dir --absolute
```

Add to PATH if needed:

```bash
export PATH="$HOME/.config/composer/vendor/bin:$PATH"
```

Install Valet:

```bash
valet install
```

Verify:

```bash
valet --version
```

---

## Common Valet Commands

Park a directory:

```bash
cd ~/Sites
valet park
```

Link a project:

```bash
cd my-project
valet link
```

Secure HTTPS:

```bash
valet secure my-project
```

Remove HTTPS:

```bash
valet unsecure my-project
```

Check status:

```bash
valet status
```

Restart:

```bash
valet restart
```

---

# Nginx

## Install

```bash
brew install nginx
```

Start:

```bash
brew services start nginx
```

Stop:

```bash
brew services stop nginx
```

Restart:

```bash
brew services restart nginx
```

Status:

```bash
brew services list
```

---

## Important Files

```text
/opt/homebrew/etc/nginx/nginx.conf
/opt/homebrew/etc/nginx/servers/
/opt/homebrew/var/log/nginx/
/opt/homebrew/var/www/
```

---

## Create Site Directory

```bash
mkdir -p ~/Sites/app/public
```

Example:

```bash
echo "Hello Nginx" > ~/Sites/app/public/index.html
```

---

## Create Virtual Host

```bash
mkdir -p /opt/homebrew/etc/nginx/servers
vi /opt/homebrew/etc/nginx/servers/app.local.conf
```

Example:

```nginx
server {
    listen 80;
    server_name app.local;

    root /Users/USERNAME/Sites/app/public;
    index index.php index.html;

    access_log /opt/homebrew/var/log/nginx/app-access.log;
    error_log  /opt/homebrew/var/log/nginx/app-error.log;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
}
```

Test:

```bash
nginx -t
```

Reload:

```bash
brew services restart nginx
```

---

## PHP-FPM Integration

Check PHP version:

```bash
php -v
```

Find PHP service:

```bash
brew services list | grep php
```

Example configuration:

```nginx
location ~ \.php$ {
    include fastcgi_params;
    fastcgi_pass 127.0.0.1:9000;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}
```

---

# Apache

macOS ships with Apache.

---

## Apache Configuration Files

```text
/etc/apache2/httpd.conf
/etc/apache2/extra/
/Library/WebServer/Documents/
```

---

## Start Apache

```bash
sudo apachectl start
```

Stop:

```bash
sudo apachectl stop
```

Restart:

```bash
sudo apachectl restart
```

Status:

```bash
sudo apachectl -S
```

Verify:

```bash
curl http://localhost
```

---

## Enable Virtual Hosts

Edit:

```bash
sudo vi /etc/apache2/httpd.conf
```

Uncomment:

```apache
Include /private/etc/apache2/extra/httpd-vhosts.conf
```

---

## Create Virtual Host

Edit:

```bash
sudo vi /etc/apache2/extra/httpd-vhosts.conf
```

Example:

```apache
<VirtualHost *:80>
    ServerName app.local
    DocumentRoot "/Users/USERNAME/Sites/app/public"

    <Directory "/Users/USERNAME/Sites/app/public">
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog "/private/var/log/apache2/app-error.log"
    CustomLog "/private/var/log/apache2/app-access.log" common
</VirtualHost>
```

Test:

```bash
sudo apachectl configtest
```

Restart:

```bash
sudo apachectl restart
```

---

## Enable PHP In Apache

Check available module:

```bash
php -v
```

Edit:

```bash
sudo vi /etc/apache2/httpd.conf
```

Load PHP module if required or use PHP-FPM.

Verify:

```bash
phpinfo();
```

---

# Local Domain Mapping

Edit:

```bash
sudo vi /etc/hosts
```

Example:

```text
127.0.0.1 app.local
127.0.0.1 api.local
127.0.0.1 admin.local
127.0.0.1 dev.local
```

Flush DNS:

```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

Verify:

```bash
ping app.local
```

---

# HTTPS / SSL

## Install mkcert

```bash
brew install mkcert
brew install nss
```

Install local CA:

```bash
mkcert -install
```

---

## Generate Certificate

```bash
mkdir -p ~/Certificates
cd ~/Certificates

mkcert app.local "*.app.local" localhost 127.0.0.1 ::1
```

Generated:

```text
app.local+4.pem
app.local+4-key.pem
```

---

## Nginx SSL Example

```nginx
server {
    listen 80;
    server_name app.local;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name app.local;

    root /Users/USERNAME/Sites/app/public;

    ssl_certificate     /Users/USERNAME/Certificates/app.local+4.pem;
    ssl_certificate_key /Users/USERNAME/Certificates/app.local+4-key.pem;

    index index.php index.html;
}
```

Test:

```bash
nginx -t
brew services restart nginx
```

---

## Apache SSL Example

Enable SSL:

```bash
sudo vi /etc/apache2/httpd.conf
```

Uncomment:

```apache
LoadModule ssl_module libexec/apache2/mod_ssl.so
Include /private/etc/apache2/extra/httpd-ssl.conf
```

Example:

```apache
<VirtualHost *:443>
    ServerName app.local

    SSLEngine on

    SSLCertificateFile "/Users/USERNAME/Certificates/app.local+4.pem"
    SSLCertificateKeyFile "/Users/USERNAME/Certificates/app.local+4-key.pem"

    DocumentRoot "/Users/USERNAME/Sites/app/public"
</VirtualHost>
```

Validate:

```bash
sudo apachectl configtest
```

Restart:

```bash
sudo apachectl restart
```

---

# Logs

## Nginx

Access Log:

```bash
tail -f /opt/homebrew/var/log/nginx/access.log
```

Error Log:

```bash
tail -f /opt/homebrew/var/log/nginx/error.log
```

Custom Site Log:

```bash
tail -f /opt/homebrew/var/log/nginx/app-error.log
```

---

## Apache

Access Log:

```bash
tail -f /var/log/apache2/access_log
```

Error Log:

```bash
tail -f /var/log/apache2/error_log
```

Custom Site Log:

```bash
tail -f /private/var/log/apache2/app-error.log
```

---

# Useful Commands

## Test Nginx

```bash
nginx -t
```

## Test Apache

```bash
sudo apachectl configtest
```

## Check Ports

```bash
lsof -i :80
lsof -i :443
```

## Restart Everything

```bash
brew services restart nginx
sudo apachectl restart
valet restart
```

---

# Recommended Structure

```text
~/Sites/
├── app/
├── api/
├── admin/
└── test/

~/Certificates/

/opt/homebrew/etc/nginx/servers/

/etc/hosts
```