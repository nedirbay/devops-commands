# Angular Deploy: Lokal Build & SCP (Git-siz usul)

Bu gollanma, Angular proýektini öz kompýuteriňizde "build" edip, emele gelen taýýar faýllary (`dist/proyekt_ady`) gönüden-göni serwere ýükläp işe girizmegi düşündirýär. Serwerde Node.js ýa-da Git gerek däl.

## Talaplar

- **Lokal kompýuter:** Node.js, Angular CLI we Angular proýektiňiz.
- **Serwer:** Ubuntu/Debian we SSH girişi.
- **SSH Açary:** Parol soramaz ýaly SSH açaryňyz (public key) serwere goşulan bolsa has gowy.

---

## 1-nji ädim: Serweri Taýýarlamak (Bir gezeklik)

```bash
# Serwere girmek
ssh root@senin_serwer_ip_adressin

# Nginx gurnamak
sudo apt update
sudo apt install nginx -y

# Proýekt üçin bukja döretmek
sudo mkdir -p /var/www/proyekt_ady

# Wajyp: Bukja ýazmak hukugyny bermek
sudo chown -R $USER:$USER /var/www/proyekt_ady
```

---

## 2-nji ädim: Nginx Konfigurasiýasy (Bir gezeklik)

```bash
sudo nano /etc/nginx/sites-available/proyekt_ady
```

Aşakdaky sazlamany ýazyň:

```nginx
server {
    listen 80;
    server_name senin-domen-adyn.com; # Domen ýok bolsa IP goýuň

    root /var/www/proyekt_ady;
    index index.html;

    location / {
        # Angular Router üçin wajyp setir
        try_files $uri $uri/ /index.html;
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

## 3-nji ädim: Proýekti Lokal Build Etmek we Serwere Ugratmak

### 1. Proýekti Build ediň

```bash
# Eger Angular CLI gurnalan bolsa
ng build --configuration production

# ýa-da
npm run build
```

Bu buýruk proýektiň içinde **`dist/proyekt_ady`** atly bukja döreder.

### 2. Faýllary Serwere Geçirmek

```bash
# Angular dist bukjasynyň içindäki faýllary serwere göçürýär
scp -r dist/proyekt_ady/* root@senin_serwer_ip:/var/www/proyekt_ady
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

echo "🚧 Proýekt build edilýär..."
ng build --configuration production

echo "🚀 Faýllar serwere iberilýär..."
scp -r dist/proyekt_ady/* $USER@$HOST:$DIR

echo "✅ Deploy tamamlandy!"
```

---

## Goşmaça: SSR (Angular Universal) üçin

Eger SSR (Server-Side Rendering) ulanýan bolsaňyz, serwerde Node.js gerek:

```bash
# Serwerde Node.js we PM2 gurnalyň
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g pm2

# Lokalda SSR build
npm run build:ssr

# Faýllary serwere iberiň
scp -r dist root@senin_serwer_ip:/var/www/proyekt_ady

# Serwerde işe giriziň
pm2 start dist/proyekt_ady/server/main.js --name "angular-ssr"
pm2 save
pm2 startup
```

---

## Goşmaça: BaseHref üýtgetmek

Eger proýektiňizi sub-bukjada (mysal: `/app`) goýmak isseňiz:

```bash
# angular.json faýlynda ýa-da build buýrugynda:
ng build --configuration production --base-href /app/
```

---

### Gysgaça Jemleme

1. Kompýuteriňde kody üýtgedýärsiň.
2. `ng build --configuration production` edýärsiň.
3. `scp` bilen `dist/proyekt_ady/*` faýllary serwere zyňýarsyň.
4. Nginx şol faýllary ulanyjylara görkezýär.