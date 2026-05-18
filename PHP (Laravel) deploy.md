# PHP (Laravel) Deploy: Nginx & PHP-FPM Usuly

Bu gollanma, PHP Laravel framework-iň proýektlerini serwere deploy etmegi düşündirýär. PHP proýektleri üçin Nginx we PHP-FPM ulanylýar.

## Talaplar

- **Lokal kompýuter:** PHP, Composer we Laravel proýektiňiz.
- **Serwer:** Ubuntu/Debian we SSH girişi.
- **PHP-FPM:** PHP kodlary işletmek üçin.
- **Composer:** Dependency management üçin.

---

## 1-nji ädim: Serweri Taýýarlamak (Bir gezeklik)

```bash
# Serwere girmek
ssh root@senin_serwer_ip_adressin

# Sistema paketlerini güncellemek
sudo apt update

# PHP we gerekli modullary gurnamak (PHP 8.2 LTS)
sudo apt install -y php8.2 php8.2-fpm php8.2-mysql php8.2-xml php8.2-mbstring php8.2-curl php8.2-zip php8.2-bcmath php8.2-gd php8.2-intl php8.2-sqlite3

# Nginx gurnamak
sudo apt install -y nginx

# Composer gurnamak
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer

# Proýekt üçin bukja döretmek
sudo mkdir -p /var/www/proyekt_ady
sudo chown -R $USER:$USER /var/www/proyekt_ady

# PHP wersiýasyny barlamak
php -version
```

---

## 2-nji ädim: Database gurnamak (MySQL/PostgreSQL)

### MySQL:

```bash
# MySQL gurnamak
sudo apt install -y mysql-server

# Howpsuzlyk sazlamalary
sudo mysql_secure_installation

# Database döretmek
sudo mysql
CREATE DATABASE db_name CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'db_user'@'localhost' IDENTIFIED BY 'db_password';
GRANT ALL PRIVILEGES ON db_name.* TO 'db_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### PostgreSQL:

```bash
# PostgreSQL gurnamak
sudo apt install -y postgresql postgresql-contrib

# Database döretmek
sudo -u postgres psql
CREATE DATABASE db_name;
CREATE USER db_user WITH PASSWORD 'db_password';
GRANT ALL PRIVILEGES ON DATABASE db_name TO db_user;
\q
```

---

## 3-nji ädim: Proýekti Serwere Ugratmak

### Lokalda:

```bash
# Vendor bukjasyny we cache-i pozmak (git-ä ibermek üçin)
rm -rf vendor/
php artisan config:clear
php artisan cache:clear

# Eger .gitignore faýly bar bolsa, faýllary git arkaly iberiň
git init
git add .
git commit -m "Initial commit"

# Serwere ibermek
scp -r * root@senin_serwer_ip:/var/www/proyekt_ady/

# ýa-da rsync ulanyp (has oňat)
rsync -avz --exclude 'vendor' --exclude 'node_modules' --exclude 'storage/logs/*' ./ root@senin_serwer_ip:/var/www/proyekt_ady/
```

### Serwerde:

```bash
# Serwere girip
ssh root@senin_serwer_ip
cd /var/www/proyekt_ady

# Dependency-leri gurnamak
composer install --no-dev --optimize-autoloader

# Eger frontend asset-leri bar bolsa (npm gurnaly bolsa)
npm install
npm run build
```

---

## 4-nji ädim: Laravel Environment Sazlamalary

```bash
# .env faýly döretmek
cp .env.example .env

# .env faýly üýtgetmek
nano .env
```

Aşakdaky sazlamany üýtgediň:

```env
APP_NAME=ProyektAdy
APP_ENV=production
APP_DEBUG=false
APP_URL=https://senin-domen-adyn.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_name
DB_USERNAME=db_user
DB_PASSWORD=db_password
```

```bash
# Application key döretmek
php artisan key:generate

# Storage we cache bukjalaryna hukuk bermek
sudo chown -R www-data:www-data /var/www/proyekt_ady
sudo chmod -R 775 /var/www/proyekt_ady/storage
sudo chmod -R 775 /var/www/proyekt_ady/bootstrap/cache

# Database migrasiýalary
php artisan migrate --force

# Config cache
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

## 5-nji ädim: Nginx Konfigurasiýasy

```bash
sudo nano /etc/nginx/sites-available/proyekt_ady
```

Aşakdaky sazlamany ýazyň:

```nginx
server {
    listen 80;
    server_name senin-domen-adyn.com; # Domen ýok bolsa IP goýuň
    root /var/www/proyekt_ady/public;

    index index.php index.html index.htm;

    # Log faýllary
    access_log /var/log/nginx/proyekt_ady-access.log;
    error_log /var/log/nginx/proyekt_ady-error.log;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP faýllary işletmek
    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    # Static faýllary keşlemek
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
        try_files $uri =404;
    }

    # Gizli faýllara göz etmek
    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

Sazlamany işjeňleşdirmek:

```bash
sudo ln -s /etc/nginx/sites-available/proyekt_ady /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## 6-nji ädim: PHP-FPM Sazlamasy

```bash
# PHP-FPM konfigurasiýasyny üýtgetmek (zerur bolsa)
sudo nano /etc/php/8.2/fpm/pool.d/www.conf

# Aşakdaky setirleri gözden geçirin:
user = www-data
group = www-data
listen = /var/run/php/php8.2-fpm.sock

# PHP-FPM-i täzeden başlatmak
sudo systemctl restart php8.2-fpm
sudo systemctl enable php8.2-fpm
```

---

## 7-nji ädim: Awtomatlaşdyrmak (Deploy Script)

**Faýl: `deploy.sh`**

```bash
#!/bin/bash

# Serwer maglumatlary (Muny üýtgediň)
USER="root"
HOST="senin_serwer_ip"
DIR="/var/www/proyekt_ady"

echo "🚀 Faýllar serwere iberilýär..."
rsync -avz --exclude 'vendor' --exclude 'node_modules' --exclude '.git' --exclude 'storage/logs/*' ./ $USER@$HOST:$DIR

echo "📦 Dependency-ler gurnalýar we sazlamalar..."
ssh $USER@$HOST << 'EOF'
cd /var/www/proyekt_ady
composer install --no-dev --optimize-autoloader
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan migrate --force
sudo chown -R www-data:www-data /var/www/proyekt_ady
sudo chmod -R 775 /var/www/proyekt_ady/storage
sudo chmod -R 775 /var/www/proyekt_ady/bootstrap/cache
EOF

echo "✅ Deploy tamamlandy!"
```

Her täzelik üçin:

```bash
sh deploy.sh
```

---

## Goşmaça: Queue Worker (Laravel Jobs)

Laravel queue worker üçin systemd serwisi döretmek:

```bash
sudo nano /etc/systemd/system/laravel-worker.service
```

```ini
[Unit]
Description=Laravel Queue Worker
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/var/www/proyekt_ady
ExecStart=/usr/bin/php /var/www/proyekt_ady/artisan queue:work --tries=3 --max-time=3600
Restart=always
RestartSec=60

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start laravel-worker
sudo systemctl enable laravel-worker
```

---

## Goşmaça: Scheduler (Laravel Task Scheduling)

Cron job goşmak:

```bash
sudo crontab -u www-data -e
```

```cron
* * * * * cd /var/www/proyekt_ady && php artisan schedule:run >> /dev/null 2>&1
```

---

## Goşmaça: SSL (HTTPS) gurmak

```bash
# Certbot gurnamak
sudo apt install certbot python3-certbot-nginx -y

# SSL sertifikat almak
sudo certbot --nginx -d senin-domen-adyn.com

# Awtomatik täzelenme
sudo certbot renew --dry-run
```

---

## Goşmaça: Redis gurnamak (Cache we Session üçin)

```bash
# Redis gurnamak
sudo apt install redis-server php8.2-redis -y

# Redis-i işe girizmek
sudo systemctl enable redis-server
sudo systemctl start redis-server
```

.env faýlynda:

```env
CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379
```

---

## Goşmaça: Laravel Horizon (Queue Monitoring)

```bash
# Horizon gurnamak
composer require laravel/horizon

# Horizon initialize
php artisan horizon:install

# Supervisor gurnamak
sudo apt install supervisor -y

# Horizon konfigurasiýasy
sudo nano /etc/supervisor/conf.d/horizon.conf
```

```ini
[program:horizon]
process_name=%(program_name)s
command=php /var/www/proyekt_ady/artisan horizon
autostart=true
autorestart=true
user=www-data
redirect_stderr=true
stdout_logfile=/var/www/proyekt_ady/storage/logs/horizon.log
```

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start horizon
```

---

## Goşmaça: Log Rotation

```bash
sudo nano /etc/logrotate.d/laravel
```

```
/var/www/proyekt_ady/storage/logs/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0644 www-data www-data
}
```

---

## Goşmaça: Useful Artisan Buýruklary

```bash
# Cache pozmak
php artisan cache:clear

# Config cache döretmek
php artisan config:cache

# Route cache döretmek
php artisan route:cache

# View cache döretmek
php artisan view:cache

# Database migrasiýa
php artisan migrate

# Database rollback
php artisan migrate:rollback

# Maintenance mode
php artisan down
php artisan up

# Storage link döretmek
php artisan storage:link
```

---

### Gysgaça Jemleme

1. PHP, Nginx we PHP-FPM serwerde gurnalýar.
2. Database (MySQL/PostgreSQL) gurnalýar.
3. Proýekt faýllary serwere iberilýär.
4. Composer dependency-leri gurnalýar.
5. Laravel .env sazlamalary we bukjalar üçin hukuklar berilýär.
6. Database migrasiýalary işledilýär.
7. Nginx we PHP-FPM düzülýär.
8. Deploy script bilen ädimleri awtomatlaşdyrmak bolýar.

**Laravel-ň artyklygy:** Artisan CLI, migration, queue, scheduler we has köp wajyp funksiýalary öz içine alýar!