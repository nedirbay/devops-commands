Düşnükli, diýmek siz serweri gaty arassa saklamak isleýärsiňiz: **Serwerde Node.js ýa-da Git gurnamazdan**, diňe kompýuteriňizde taýýarlanan (build edilen) statiki faýllary serwere zyňmak. Bu usul has howpsuz we serweriň resurslaryny tygşytlaýar.

Ine, **Lokal Build -> SCP (Faýl geçirmek) -> Nginx** usuly üçin täzelenen gollanma:

---

# Vue.js Deploy: Lokal Build & SCP (Git-siz usul)

Bu gollanma, Vue proýektini öz kompýuteriňizde "build" edip, emele gelen taýýar faýllary (`dist`) gönüden-göni serwere ýükläp işe girizmegi düşündirýär. Serwerde Node.js ýa-da Git gerek däl.

## Talaplar

- **Lokal kompýuter:** Node.js we Vue proýektiňiz.
- **Serwer:** Ubuntu/Debian we SSH girişi.
- **SSH Açary:** Parol soramaz ýaly SSH açaryňyz (public key) serwere goşulan bolsa has gowy (hökman däl, ýöne aňsatlaşdyrýar).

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

# Wajyp: Bukja ýazmak hukugyny bermek (Faýllary ýükläp bilmek üçin)
# Eger siz 'root' bolup girýän bolsaňyz bu ädim gerek däl,
# ýöne 'ubuntu' ýaly ulanyjy bolsaňyz, aşakdaky buýrugy ýazyň:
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

    # Üns beriň: Bu ýerde 'dist' goşmaýarys, sebäbi faýllary göni şu bukja atarys
    root /var/www/proyekt_ady;
    index index.html;

    location / {
        # Vue Router (History mode) üçin wajyp setir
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

Indi hemme işi öz kompýuteriňizde (Local) edýärsiňiz.

### 1. Proýekti Build ediň

Terminalda proýektiňiziň bukjasyna baryň we build buýrugyny beriň:

```bash
npm run build
```

Bu buýruk proýektiň içinde **`dist`** atly bukja döreder.

### 2. Faýllary Serwere Geçirmek (SCP arkaly)

`dist` bukjasynyň **içindäki** faýllary serwere göçürmeli. Aşakdaky buýrugy ulanyň (Windows-da Powershell ýa-da Git Bash, Mac/Linux-da Terminal):

```bash
# 'dist' bukjasynyň içindäki hemme zady (*) serwerdäki bukja göçürýär
scp -r dist/* root@senin_serwer_ip:/var/www/proyekt_ady
```

_Bellik: Eger serwere `root` däl-de başga ulanyjy (mysal üçin `ubuntu`) bilen girýän bolsaňyz, `root` ýerine şol ady ýazyň._

---

## 4-nji ädim: Awtomatlaşdyrmak (Deploy Script)

Her gezek uzyn `scp` buýrugyny ýazmazlyk üçin, proýektiňiziň kök bukjasynda `deploy.sh` atly faýl dörediň we muny içine ýazyň:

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
scp -r dist/* $USER@$HOST:$DIR

echo "✅ Deploy tamamlandy!"
```

Indi terminalda her gezek täzelemek üçin diňe şu buýrugy ýazmak ýeterlik bolar:

```bash
sh deploy.sh
```

_(Windows ulanyjylary üçin Git Bash ulanmak maslahat berilýär, ýa-da `deploy.ps1` edip PowerShell script ýazmaly)._

---

### Gysgaça Jemleme

Siziň proseduraňyz şeýle işleýär:

1.  Kompýuteriňde kody üýtgedýärsiň.
2.  `npm run build` edýärsiň (HTML/CSS/JS faýllar döreýär).
3.  `scp` bilen şol faýllary serwere zyňýarsyň.
4.  Nginx şol faýllary ulanyjylara görkezýär.

Git serwerde ulanylmaýar, serwer gaty ýeňil işleýär.
