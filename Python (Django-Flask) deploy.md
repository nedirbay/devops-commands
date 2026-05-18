# Python (Django/Flask) Deploy: Gunicorn & Nginx Usuly

Bu gollanma, Django ýa-da Flask backend proýektlerini serwere deploy etmegi düşündirýär. Python proýektleri üçin Gunicorn WSGI server we Nginx ulanylýar.

## Talaplar

- **Lokal kompýuter:** Python 3 we Django/Flask proýektiňiz.
- **Serwer:** Ubuntu/Debian we SSH girişi.
- **Gunicorn:** WSGI server üçin.
- **Supervisor:** Prosesleri dolandyrmak üçin (köplenç ulanylýan).

---

## 1-nji ädim: Serweri Taýýarlamak (Bir gezeklik)

```bash
# Serwere girmek
ssh root@senin_serwer_ip_adressin

# Sistema paketlerini güncellemek
sudo apt update
sudo apt install -y python3 python3-pip python3-venv nginx

# Proýekt üçin bukja döretmek
sudo mkdir -p /var/www/proyekt_ady
sudo chown -R $USER:$USER /var/www/proyekt_ady
```

---

## 2-nji ädim: Python Virtual Environment we Dependencies

```bash
# Serwerde proýekt bukjasyna girip
cd /var/www/proyekt_ady

# Virtual environment döretmek
python3 -m venv venv

# Virtual environment işe girizmek
source venv/bin/activate

# Gunicorn gurnamak
pip install gunicorn

# Proýektiň dependency-lerini gurnamak
pip install -r requirements.txt

# Django üçin goşmaça:
pip install gunicorn
```

---

## 3-nji ädim: Proýekti Serwere Ugratmak

### Lokalda (kompýuteriňizde):

```bash
# requirements.txt döretmek (eger ýok bolsa)
pip freeze > requirements.txt

# Faýllary serwere iberiň
rsync -avz --exclude 'venv' --exclude '__pycache__' --exclude '*.pyc' ./ root@senin_serwer_ip:/var/www/proyekt_ady
```

---

## 4-nji ädim: Gunicorn bilen Django/Flask İşe Girizmek

### Django üçin:

```bash
# Serwerde
cd /var/www/proyekt_ady
source venv/bin/activate

# Database migrasiýalary (Django)
python manage.py migrate
python manage.py collectstatic --noinput

# Gunicorn bilen işe girizmek (test üçin)
gunicorn --bind 0.0.0.0:8000 proyekt_ady.wsgi:application
```

### Flask üçin:

```bash
# Serwerde
cd /var/www/proyekt_ady
source venv/bin/activate

# Gunicorn bilen işe girizmek (test üçin)
gunicorn --bind 0.0.0.0:8000 app:app
# (app:app - birinji "app" faýlyň ady, ikinji "app" Flask application ady)
```

---

## 5-nji ädim: Systemd Service döretmek

Systemd serwis dörediň, şeýlelikde Gunicorn awtomatik başlasyn:

```bash
sudo nano /etc/systemd/system/proyekt_ady.service
```

Aşakdaky mazmuny ýazyň:

```ini
[Unit]
Description=Gunicorn daemon for proyekt_ady
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/var/www/proyekt_ady
ExecStart=/var/www/proyekt_ady/venv/bin/gunicorn \
          --workers 3 \
          --bind unix:proyekt_ady.sock \
          --access-logfile /var/www/proyekt_ady/access.log \
          --error-logfile /var/www/proyekt_ady/error.log \
          proyekt_ady.wsgi:application
# Flask üçin: app:app ýazyň

[Install]
WantedBy=multi-user.target
```

Serwisi işe girizmek:

```bash
sudo systemctl start proyekt_ady
sudo systemctl enable proyekt_ady
```

---

## 6-nji ädim: Nginx Konfigurasiýasy

```bash
sudo nano /etc/nginx/sites-available/proyekt_ady
```

Aşakdaky sazlamany ýazyň:

```nginx
server {
    listen 80;
    server_name senin-domen-adyn.com; # Domen ýok bolsa IP goýuň

    location /static/ {
        alias /var/www/proyekt_ady/static/;
    }

    location /media/ {
        alias /var/www/proyekt_ady/media/;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/var/www/proyekt_ady/proyekt_ady.sock;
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

## 7-nji ädim: Awtomatlaşdyrmak (Deploy Script)

**Faýl: `deploy.sh`**

```bash
#!/bin/bash

# Serwer maglumatlary (Muny üýtgediň)
USER="root"
HOST="senin_serwer_ip"
DIR="/var/www/proyekt_ady"
SERVICE="proyekt_ady"

echo "🚀 Faýllar serwere iberilýär..."
rsync -avz --exclude 'venv' --exclude '__pycache__' --exclude '*.pyc' ./ $USER@$HOST:$DIR

echo "🔄 Serwis täzelenýär..."
ssh $USER@$HOST << 'EOF'
cd /var/www/proyekt_ady
source venv/bin/activate
pip install -r requirements.txt

# Django üçin:
python manage.py migrate
python manage.py collectstatic --noinput

# Serwisi täzeden başlatmak
sudo systemctl restart proyekt_ady
EOF

echo "✅ Deploy tamamlandy!"
```

Her täzelik üçin:

```bash
sh deploy.sh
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

## Goşmaça: Django goşmaça sazlamalar

```python
# settings.py faýlynda üýtgeşmeler:

DEBUG = False
ALLOWED_HOSTS = ['senin-domen-adyn.com', 'senin_serwer_ip']

STATIC_ROOT = '/var/www/proyekt_ady/static/'
MEDIA_ROOT = '/var/www/proyekt_ady/media/'

# Database (PostgreSQL ulanmak maslahat berilýär)
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'db_name',
        'USER': 'db_user',
        'PASSWORD': 'db_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

---

## Goşmaça: PostgreSQL gurnamak

```bash
# PostgreSQL gurnamak
sudo apt install postgresql postgresql-contrib -y

# Database döretmek
sudo -u postgres psql
CREATE DATABASE db_name;
CREATE USER db_user WITH PASSWORD 'db_password';
ALTER ROLE db_user SET client_encoding TO 'utf8';
ALTER ROLE db_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE db_user SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE db_name TO db_user;
\q
```

---

## Goşmaça: Supervisor (alternativa Systemd-e)

```bash
# Supervisor gurnamak
sudo apt install supervisor -y

# Konfigurasiýa faýly döretmek
sudo nano /etc/supervisor/conf.d/proyekt_ady.conf
```

```ini
[program:proyekt_ady]
directory=/var/www/proyekt_ady
command=/var/www/proyekt_ady/venv/bin/gunicorn --workers 3 --bind unix:proyekt_ady.sock proyekt_ady.wsgi:application
user=www-data
autostart=true
autorestart=true
stderr_logfile=/var/www/proyekt_ady/error.log
stdout_logfile=/var/www/proyekt_ady/access.log
```

```bash
# Supervisor täzelenmek
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl restart proyekt_ady
```

---

### Gysgaça Jemleme

1. Python, pip we Nginx serwerde gurnalýar.
2. Virtual environment döredilýär we dependency-ler gurnalýar.
3. Faýllar `rsync` bilen serwere iberilýär.
4. Gunicorn systemd serwis hökmünde işledilýär.
5. Nginx reverse proxy we static faýllar üçin ulanylýar.
6. Deploy script bilen ädimleri awtomatlaşdyrmak bolýar.