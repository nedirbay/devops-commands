# Node.js (Express) Deploy: PM2 & SCP Usuly

Bu gollanma, Node.js/Express backend proýektini serwere deploy etmegi düşündirýär. Backend proýektleri üçin serwerde Node.js işletmeli we PM2 prosess manager ulanmaly.

## Talaplar

- **Lokal kompýuter:** Node.js we Express proýektiňiz.
- **Serwer:** Ubuntu/Debian we SSH girişi.
- **PM2:** Node.js prosesslerini dolandyrmak üçin.

---

## 1-nji ädim: Serweri Taýýarlamak (Bir gezeklik)

```bash
# Serwere girmek
ssh root@senin_serwer_ip_adressin

# Nginx gurnamak (reverse proxy üçin)
sudo apt update
sudo apt install nginx -y

# Node.js gurnamak (v20 LTS)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# PM2 gurnamak (global)
sudo npm install -g pm2

# Proýekt üçin bukja döretmek
sudo mkdir -p /var/www/proyekt_ady
sudo chown -R $USER:$USER /var/www/proyekt_ady
```

---

## 2-nji ädim: Nginx Reverse Proxy Konfigurasiýasy

Nginx-i reverse proxy hökmünde düzeliň, şeýlelikde Node.js aplikasiýasy Nginx arkaly işleýär.

```bash
sudo nano /etc/nginx/sites-available/proyekt_ady
```

Aşakdaky sazlamany ýazyň:

```nginx
server {
    listen 80;
    server_name senin-domen-adyn.com; # Domen ýok bolsa IP goýuň

    location / {
        proxy_pass http://localhost:3000; # Porty üýtgediň (e.g., 3000, 8080)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_cache_bypass $http_upgrade;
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

## 3-nji ädim: Proýekti Serwere Ugratmak

### 1. Lokalda package.json barada dependency-leri gözden geçir

```bash
# Proýektiňiziň porty gözden geçirin (mysal: 3000)
# app.js ýa-da index.js faýlynda:
# const PORT = process.env.PORT || 3000;
```

### 2. Faýllary Serwere Geçirmek

```bash
# Hemme faýllary serwere göçürmek (node_modules-dan başga)
scp -r * root@senin_serwer_ip:/var/www/proyekt_ady

# ýa-da rsync ulanyp (has oňat):
rsync -avz --exclude 'node_modules' ./ root@senin_serwer_ip:/var/www/proyekt_ady
```

### 3. Serwerde Dependency-leri Gurnamak we İşe Girizmek

```bash
# Serwere girip
ssh root@senin_serwer_ip
cd /var/www/proyekt_ady

# Production dependency-leri gurnamak
npm install --production

# PM2 bilen işe girizmek
pm2 start npm --name "proyekt_ady" -- start
# ýa-da esgasy faýl bar bolsa:
pm2 start index.js --name "proyekt_ady"

# PM2 awtomatik başlamagy sazlamak
pm2 save
pm2 startup
```

---

## 4-nji ädim: Awtomatlaşdyrmak (Deploy Script)

**Faýl: `deploy.sh`**

```bash
#!/bin/bash

# Serwer maglumatlary (Muny üýtgediň)
USER="root"
HOST="senin_serwer_ip"
DIR="/var/www/proyekt_ady"
APP_NAME="proyekt_ady"

echo "🚀 Faýllar serwere iberilýär..."
rsync -avz --exclude 'node_modules' ./ $USER@$HOST:$DIR

echo "📦 Dependency-ler gurnalýar we aplikasiýa täzelenýär..."
ssh $USER@$HOST << 'EOF'
cd /var/www/proyekt_ady
npm install --production
pm2 restart proyekt_ady
EOF

echo "✅ Deploy tamamlandy!"
```

Her täzelik üçin:

```bash
sh deploy.sh
```

---

## Goşmaça: Environment Variables

Environment variables üçin `.env` faýlyny serwerde dörediň:

```bash
# Serwerde
cd /var/www/proyekt_ady
nano .env

# .env faýlynyň içinde:
NODE_ENV=production
PORT=3000
DATABASE_URL=mongodb://localhost:27017/db
JWT_SECRET=sizinz_gizlin_ajanyp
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

## Goşmaça: PM2 buýruklary

```bash
# Prosesleri görüp
pm2 list

# Loglary görmek
pm2 logs proyekt_ady

# Prosesi duruzmak
pm2 stop proyekt_ady

# Prosesi täzeden başlatmak
pm2 restart proyekt_ady

# Prosesi pozmak
pm2 delete proyekt_ady

# Monitoring
pm2 monit
```

---

### Gysgaça Jemleme

1. Node.js we PM2 serwerde gurnalýar.
2. Faýllar `rsync` bilen serwere iberilýär.
3. `npm install --production` dependency-leri gurnaýar.
4. PM2 aplikasiýany işledýär we Nginx reverse proxy edýär.
5. PM2 restart bilen täzelikler işläp başlaýar.