# Ruby on Rails Deploy: Puma & Nginx Usuly

Bu gollanma, Ruby on Rails backend proýektlerini serwere deploy etmegi düşündirýär. Rails proýektleri üçin Puma application server we Nginx reverse proxy ulanylýar.

## Talaplar

- **Lokal kompýuter:** Ruby, Rails we proýektiňiz.
- **Serwer:** Ubuntu/Debian we SSH girişi.
- **Ruby Version Manager (rbenv ýa-da rvm)**: Ruby wersiýasyny dolandyrmak üçin.
- **Puma**: Application server.
- **PostgreSQL/MySQL**: Database (zerur bolsa).

---

## 1-nji ädim: Serweri Taýýarlamak (Bir gezeklik)

```bash
# Serwere girmek
ssh root@senin_serwer_ip_adressin

# Sistema paketlerini güncellemek
sudo apt update
sudo apt install -y curl git nodejs yarn build-essential libssl-dev libreadline-dev zlib1g-dev libsqlite3-dev

# PostgreSQL gurnamak (eger PostgreSQL ulanýan bolsaňyz)
sudo apt install -y postgresql postgresql-contrib libpq-dev

# MySQL gurnamak (eger MySQL ulanýan bolsaňyz)
sudo apt install -y mysql-server libmysqlclient-dev

# Nginx gurnamak
sudo apt install -y nginx

# Proýekt üçin bukja döretmek
sudo mkdir -p /var/www/proyekt_ady
sudo chown -R $USER:$USER /var/www/proyekt_ady
```

---

## 2-nji ädim: Ruby gurnamak (rbenv)

```bash
# rbwen gurnamak
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
source ~/.bashrc

# ruby-build gurnamak
git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build

# Ruby gurnamak (soňky wersiýa, mysal: 3.2.2)
rbenv install 3.2.2
rbenv global 3.2.2

# Ruby wersiýasyny barlamak
ruby -version

# Bundler gurnamak
gem install bundler
```

---

## 3-nji ädim: Database döretmek

### PostgreSQL:

```bash
sudo -u postgres psql
CREATE DATABASE db_name;
CREATE USER db_user WITH PASSWORD 'db_password';
ALTER ROLE db_user SET client_encoding TO 'utf8';
ALTER ROLE db_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE db_user SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE db_name TO db_user;
\q
```

### MySQL:

```bash
sudo mysql
CREATE DATABASE db_name CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'db_user'@'localhost' IDENTIFIED BY 'db_password';
GRANT ALL PRIVILEGES ON db_name.* TO 'db_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## 4-nji ädim: Proýekti Serwere Ugratmak

### Lokalda:

```bash
# Gemfile.lock we cache-i gözden geçirin
# Eger git ulanýan bolsaňyz:
git init
git add .
git commit -m "Initial commit"

# Serwere ibermek
rsync -avz --exclude '.git' --exclude 'node_modules' --exclude 'tmp' --exclude 'log' ./ root@senin_serwer_ip:/var/www/proyekt_ady/
```

### Serwerde:

```bash
# Serwere girip
ssh root@senin_serwer_ip
cd /var/www/proyekt_ady

# Dependency-leri gurnamak
bundle config set --local deployment 'true'
bundle config set --local without 'development test'
bundle install

# Database migrasiýalary
rails db:migrate RAILS_ENV=production

# Assets precompile
rails assets:precompile RAILS_ENV=production

# Secret key base döretmek
rails secret
# Şol bahany .env ýa-da environment variable hökmünde goýuň
```

---

## 5-nji ädim: Environment Variables

```bash
# .env faýly döretmek
nano /var/www/proyekt_ady/.env
```

Aşakdaky sazlamany ýazyň:

```env
RAILS_ENV=production
RAILS_LOG_TO_STDOUT=true
RAILS_SERVE_STATIC_FILES=true
SECRET_KEY_BASE=sizinz_gizlin_ajanyp_bahasy
DATABASE_URL=postgresql://db_user:db_password@localhost/db_name
```

---

## 6-nji ädim: Puma Configuration

Rails-ň başga Puma config faýly bar (config/puma.rb). Ony gözden geçirin:

```ruby
# config/puma.rb
workers Integer(ENV.fetch("WEB_CONCURRENCY") { 2 })
threads_count = Integer(ENV.fetch("MAX_THREADS") { 5 })
threads threads_count, threads_count

preload_app!

rackup      DefaultRackup
port        ENV.fetch("PORT") { 3000 }
environment ENV.fetch("RAILS_ENV") { "development" }

on_worker_boot do
  ActiveRecord::Base.establish_connection
end

# Production üçin goşmaça
pidfile ENV.fetch("PIDFILE") { "tmp/pids/server.pid" }
```

---

## 7-nji ädim: Systemd Service döretmek

```bash
sudo nano /etc/systemd/system/proyekt_ady.service
```

Aşakdaky mazmuny ýazyň:

```ini
[Unit]
Description=Rails Application - proyekt_ady
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/var/www/proyekt_ady
Environment=RAILS_ENV=production
Environment=SECRET_KEY_BASE=sizinz_gizlin_ajanyp_bahasy
ExecStart=/home/ubuntu/.rbenv/shims/bundle exec puma -C config/puma.rb
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Serwisi işe girizmek:

```bash
# Bukjalar üçin hukuk bermek
sudo chown -R www-data:www-data /var/www/proyekt_ady
sudo chmod -R 755 /var/www/proyekt_ady

# tmp/pids bukja döretmek
mkdir -p /var/www/proyekt_ady/tmp/pids
sudo chown -R www-data:www-data /var/www/proyekt_ady/tmp

# Serwisi başlatmak
sudo systemctl daemon-reload
sudo systemctl start proyekt_ady
sudo systemctl enable proyekt_ady

# Statusy barlamak
sudo systemctl status proyekt_ady

# Loglary görmek
sudo journalctl -u proyekt_ady -f
```

---

## 8-nji ädim: Nginx Reverse Proxy Konfigurasiýasy

```bash
sudo nano /etc/nginx/sites-available/proyekt_ady
```

Aşakdaky sazlamany ýazyň:

```nginx
upstream proyekt_ady {
    server unix:///var/www/proyekt_ady/tmp/sockets/puma.sock fail_timeout=0;
}

server {
    listen 80;
    server_name senin-domen-adyn.com; # Domen ýok bolsa IP goýuň
    root /var/www/proyekt_ady/public;

    # Log faýllary
    access_log /var/log/nginx/proyekt_ady-access.log;
    error_log /var/log/nginx/proyekt_ady-error.log;

    location / {
        proxy_pass http://proyekt_ady;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 90;
    }

    # Static assets
    location ~ ^/(assets|packs)/ {
        gzip_static on;
        expires max;
        add_header Cache-Control public;
    }

    # Uploads (ActiveStorage)
    location /uploads/ {
        alias /var/www/proyekt_ady/storage/;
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

## 9-nji ädim: Awtomatlaşdyrmak (Deploy Script)

**Faýl: `deploy.sh`**

```bash
#!/bin/bash

# Serwer maglumatlary (Muny üýtgediň)
USER="root"
HOST="senin_serwer_ip"
DIR="/var/www/proyekt_ady"
SERVICE="proyekt_ady"

echo "🚀 Faýllar serwere iberilýär..."
rsync -avz --exclude '.git' --exclude 'node_modules' --exclude 'tmp' --exclude 'log' ./ $USER@$HOST:$DIR

echo "📦 Dependency-ler gurnalýar we migrasiýalar..."
ssh $USER@$HOST << 'EOF'
cd /var/www/proyekt_ady
bundle install --deployment --without development test
rails db:migrate RAILS_ENV=production
rails assets:precompile RAILS_ENV=production
sudo chown -R www-data:www-data /var/www/proyekt_ady
sudo systemctl restart proyekt_ady
EOF

echo "✅ Deploy tamamlandy!"
```

Her täzelik üçin:

```bash
sh deploy.sh
```

---

## Goşmaça: Capistrano (Professional Deploy)

Capistrano deploy awtomatlaşdyrmak üçin professional gural:

```ruby
# Gemfile-da
group :development do
  gem 'capistrano'
  gem 'capistrano-rails'
  gem 'capistrano-bundler'
  gem 'capistrano-rbenv'
end
```

```bash
# Lokalda
bundle install
bundle exec cap install

# config/deploy.rb faýlyny düzmek
# Şol faýlda serwer maglumatlaryny we deploy ädimlerini görkezmeli
```

---

## Goşmaça: Sidekiq (Background Jobs)

Sidekiq üçin systemd serwisi:

```bash
sudo nano /etc/systemd/system/sidekiq.service
```

```ini
[Unit]
Description=Sidekiq Background Jobs
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/var/www/proyekt_ady
Environment=RAILS_ENV=production
ExecStart=/home/ubuntu/.rbenv/shims/bundle exec sidekiq -e production
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl start sidekiq
sudo systemctl enable sidekiq
```

---

## Goşmaça: Redis gurnamak (Sidekiq we Cache üçin)

```bash
# Redis gurnamak
sudo apt install redis-server -y

# Redis-i işe girizmek
sudo systemctl enable redis-server
sudo systemctl start redis-server
```

.env faýlynda:

```env
REDIS_URL=redis://localhost:6379/0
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

## Goşmaça: Whenever (Cron Jobs)

```ruby
# Gemfile-da
gem 'whenever', require: false
```

```bash
# Cron joblary döretmek
bundle exec wheneverize .
```

```ruby
# config/schedule.rb
every 1.day do
  runner "SomeClass.some_method"
end

every :hour do
  runner "AnotherClass.another_method"
end
```

```bash
# Cron joblary güncellemek
bundle exec whenever --update-crontab
```

---

## Goşmaça: Log Rotation

```bash
sudo nano /etc/logrotate.d/rails
```

```
/var/www/proyekt_ady/log/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0644 www-data www-data
    sharedscripts
    postrotate
        systemctl reload proyekt_ady > /dev/null
    endscript
}
```

---

## Goşmaça: Useful Rails Buýruklary

```bash
# Rails console
rails console RAILS_ENV=production

# Database migrasiýa
rails db:migrate RAILS_ENV=production

# Database rollback
rails db:rollback RAILS_ENV=production

# Assets precompile
rails assets:precompile RAILS_ENV=production

# Cache clear
rails tmp:cache:clear

# Log clear
rails log:clear

# Routes görüp
rails routes

# Secret key döretmek
rails secret

# Database reset (ähtiyatly!)
rails db:reset RAILS_ENV=production
```

---

## Goşmaça: Systemd buýruklary

```bash
# Serwisi başlatmak
sudo systemctl start proyekt_ady

# Serwisi duruzmak
sudo systemctl stop proyekt_ady

# Serwisi täzeden başlatmak
sudo systemctl restart proyekt_ady

# Serwisi işletmek (enable)
sudo systemctl enable proyekt_ady

# Statusy görmek
sudo systemctl status proyekt_ady

# Loglary görmek
sudo journalctl -u proyekt_ady -f
```

---

### Gysgaça Jemleme

1. Ruby (rbenv) we gerekli dependency-ler serwerde gurnalýar.
2. Database (PostgreSQL/MySQL) gurnalýar.
3. Proýekt faýllary serwere iberilýär.
4. Bundle dependency-leri gurnalýar.
5. Database migrasiýalary we assets precompile işledilýär.
6. Puma systemd serwis hökmünde işledilýär.
7. Nginx reverse proxy we static assets üçin ulanylýar.
8. Deploy script bilen ädimleri awtomatlaşdyrmak bolýar.

**Rails-ň artyklygy:** Convention over configuration, Asset Pipeline, Active Record, we has köp wajyp funksiýalary öz içine alýar!