# React.js Deploy: Lokal Build & SCP (Git-siz usul)

Bu gollanma, React proýektini öz kompýuteriňizde "build" edip, emele gelen taýýar faýllary (`build`) gönüden-göni serwere ýükläp işe girizmegi düşündirýär. Serwerde Node.js ýa-da Git gerek däl.

## Talaplar

- **Lokal kompýuter:** Node.js we React proýektiňiz.
- **Serwer:** Ubuntu/Debian we SSH girişi.
- **SSH Açary:** Parol soramaz ýaly SSH açaryňyz (public key) serwere goşulan bolsa has gowy.

---

## 1-nji ädim: Serweri Taýýarlamak (Bir gezeklik)

Ilki bilen serwere girip, Nginx gurnalyň we boş bukja döredeliň.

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

Nginx-e faýllary nireden okamalydugyny aýdalyň.

```bash
sudo nano /etc/nginx/sites-available/proyekt_ady
```

Aşakdaky sazlamany ýazyň:

```nginx
server {
    listen 80;
    server_name senin-domen-adyn.com; # Domen ýok bolsa IP goýuň

    # React build faýllary şu bukjada bolar
    root /var/www/proyekt_ady;
    index index.html;

    location / {
        # React Router üçin wajyp setir
        try_files $uri $uri/ /index.html;
    }
}
```

Sazlamany işjeňleşdirmek we Nginx-i täzelemek:

```bash
sudo ln -s /etc/nginx/sites-available/proyekt_ady /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## 3-nji ädim: Proýekti Lokal Build Etmek we Serwere Ugratmak

### 1. Proýekti Build ediň

```bash
npm run build
```

Bu buýruk proýektiň içinde **`build`** atly bukja döreder.

### 2. Faýllary Serwere Geçirmek (SCP arkaly)

```bash
# 'build' bukjasynyň içindäki hemme zady serwerdäki bukja göçürýär
scp -r build/* root@senin_serwer_ip:/var/www/proyekt_ady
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
npm run build

echo "🚀 Faýllar serwere iberilýär..."
scp -r build/* $USER@$HOST:$DIR

echo "✅ Deploy tamamlandy!"
```

Her täzelik üçin:

```bash
sh deploy.sh
```

---

## Goşmaça: SSR (Next.js) üçin

Eger Next.js ulanýan bolsaňyz, serwerde Node.js gerek bolar:

```bash
# Serwerde
npm install -g pm2

# Lokalda
npm run build
scp -r .next package.json package-lock.json root@senin_serwer_ip:/var/www/proyekt_ady

# Serwerde
cd /var/www/proyekt_ady
npm install --production
pm2 start npm --name "nextjs" -- start
pm2 save
pm2 startup
```

---

### Gysgaça Jemleme

1. Kompýuteriňde kody üýtgedýärsiň.
2. `npm run build` edýärsiň.
3. `scp` bilen faýllary serwere zyňýarsyň.
4. Nginx şol faýllary ulanyjylara görkezýär.