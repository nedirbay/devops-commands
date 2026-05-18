# Go (Golang) Deploy: Binary & Systemd Usuly

Bu gollanma, Go backend proýektlerini serwere deploy etmegi düşündirýär. Go proýektleri üçin binary kompilasiýa edilip, systemd bilen işledilýär.

## Talaplar

- **Lokal kompýuter:** Go SDK we proýektiňiz.
- **Serwer:** Ubuntu/Debian we SSH girişi.
- **Go runtime gerek däl** - binary faýl özü ýerine ýetirilýär.

---

## 1-nji ädim: Serweri Taýýarlamak (Bir gezeklik)

```bash
# Serwere girmek
ssh root@senin_serwer_ip_adressin

# Sistema paketlerini güncellemek
sudo apt update
sudo apt install -y nginx

# Proýekt üçin bukja döretmek
sudo mkdir -p /var/www/proyekt_ady
sudo chown -R $USER:$USER /var/www/proyekt_ady
```

---

## 2-nji ädim: Lokalda Binary Kompilasiýa Etmek

Go proýektiňizi lokal kompýuteriňizde kompilasiýa ediň:

```bash
# Proýekt bukjasyna baryň
cd /path/to/proyekt_ady

# Linux üçin kompilasiýa (Mac/Windows ulanýan bolsaňyz)
GOOS=linux GOARCH=amd64 go build -o proyekt_ady

# Eger Linux ulanýan bolsaňyz
go build -o proyekt_ady

# Eger main.go başga faýlda bolsa
go build -o proyekt_ady ./cmd/server/main.go
```

Bu `proyekt_ady` atly executable binary faýl döreder.

---

## 3-nji ädim: Binary we Konfigurasiýa Faýllaryny Serwere Ugratmak

```bash
# Binary faýly serwere iberiň
scp proyekt_ady root@senin_serwer_ip:/var/www/proyekt_ady/

# Eger konfigurasiýa faýllary bar bolsa (config.yaml, .env, ş.m.)
scp config.yaml root@senin_serwer_ip:/var/www/proyekt_ady/

# Eger static faýllar bar bolsa
scp -r static/ root@senin_serwer_ip:/var/www/proyekt_ady/

# Eger templates bar bolsa
scp -r templates/ root@senin_serwer_ip:/var/www/proyekt_ady/
```

---

## 4-nji ädim: Binary Faýla İcra Hukugyny Bermek

```bash
# Serwerde
ssh root@senin_serwer_ip
cd /var/www/proyekt_ady

# Binary faýla icra hukugy bermek
chmod +x proyekt_ady

# Test edip görmek
./proyekt_ady
```

---

## 5-nji ädim: Systemd Service döretmek

Systemd serwis dörediň, şeýlelikde Go aplikasiýasy awtomatik başlasyn:

```bash
sudo nano /etc/systemd/system/proyekt_ady.service
```

Aşakdaky mazmuny ýazyň:

```ini
[Unit]
Description=Go Application - proyekt_ady
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/var/www/proyekt_ady
ExecStart=/var/www/proyekt_ady/proyekt_ady
Restart=on-failure
RestartSec=5
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=proyekt_ady

# Environment variables (zerur bolsa)
Environment=PORT=8080
Environment=GIN_MODE=release

[Install]
WantedBy=multi-user.target
```

Serwisi işe girizmek:

```bash
sudo systemctl daemon-reload
sudo systemctl start proyekt_ady
sudo systemctl enable proyekt_ady

# Statusy barlamak
sudo systemctl status proyekt_ady

# Loglary görmek
sudo journalctl -u proyekt_ady -f
```

---

## 6-nji ädim: Nginx Reverse Proxy Konfigurasiýasy

```bash
sudo nano /etc/nginx/sites-available/proyekt_ady
```

Aşakdaky sazlamany ýazyň:

```nginx
server {
    listen 80;
    server_name senin-domen-adyn.com; # Domen ýok bolsa IP goýuň

    location / {
        proxy_pass http://localhost:8080; # Go porty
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

## 7-nji ädim: Awtomatlaşdyrmak (Deploy Script)

**Faýl: `deploy.sh`**

```bash
#!/bin/bash

# Serwer maglumatlary (Muny üýtgediň)
USER="root"
HOST="senin_serwer_ip"
DIR="/var/www/proyekt_ady"
SERVICE="proyekt_ady"

echo "🔨 Binary kompilasiýa edilýär..."
GOOS=linux GOARCH=amd64 go build -o proyekt_ady

echo "🚀 Binary serwere iberilýär..."
scp proyekt_ady $USER@$HOST:$DIR/

# Konfigurasiýa faýllary bar bolsa
if [ -f "config.yaml" ]; then
    scp config.yaml $USER@$HOST:$DIR/
fi

echo "🔄 Serwis täzelenýär..."
ssh $USER@$HOST << 'EOF'
chmod +x /var/www/proyekt_ady/proyekt_ady
sudo systemctl restart proyekt_ady
EOF

echo "✅ Deploy tamamlandy!"
```

Her täzelik üçin:

```bash
sh deploy.sh
```

---

## Goşmaça: Cross-Compilation (Dürli OS-ler üçin)

Eger dürli operasion sistemalar üçin binary döretmek isseňiz:

```bash
# Linux (amd64)
GOOS=linux GOARCH=amd64 go build -o proyekt_ady-linux

# Linux (arm64 - Raspberry Pi)
GOOS=linux GOARCH=arm64 go build -o proyekt_ady-arm64

# Windows
GOOS=windows GOARCH=amd64 go build -o proyekt_ady.exe

# macOS (Intel)
GOOS=darwin GOARCH=amd64 go build -o proyekt_ady-darwin-amd64

# macOS (Apple Silicon)
GOOS=darwin GOARCH=arm64 go build -o proyekt_ady-darwin-arm64
```

---

## Goşmaça: Environment Variables

Go proýektiňizde environment variables ulanmak:

```go
// Go kodynda
package main

import (
    "os"
    "github.com/joho/godotenv"
)

func main() {
    // .env faýlyny okamak (development üçin)
    godotenv.Load()

    // Environment variable almak
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    dbURL := os.Getenv("DATABASE_URL")
}
```

systemd serwis faýlynda goşmaça:

```ini
Environment=PORT=8080
Environment=DATABASE_URL=postgres://user:pass@localhost:5432/db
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

## Goşmaça: Go proýektinde graceful shutdown

```go
package main

import (
    "context"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

func main() {
    server := &http.Server{Addr: ":8080"}

    // Graceful shutdown üçin
    go func() {
        if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            log.Fatalf("Server error: %v", err)
        }
    }()

    // Signal täzelemek
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    log.Println("Server shutdown...")
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    if err := server.Shutdown(ctx); err != nil {
        log.Fatal("Server shutdown error:", err)
    }
}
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

# Serwisi öçürmek (disable)
sudo systemctl disable proyekt_ady

# Statusy görmek
sudo systemctl status proyekt_ady

# Loglary görmek
sudo journalctl -u proyekt_ady -f
```

---

### Gysgaça Jemleme

1. Go proýekti lokal kompýuterde Linux üçin kompilasiýa edilýär.
2. Binary faýl serwere iberilýär (Go runtime gerek däl!).
3. Systemd serwis döredilýär we binary işledilýär.
4. Nginx reverse proxy hökmünde ulanylýar.
5. Deploy script bilen ädimleri awtomatlaşdyrmak bolýar.

**Go-ň esasy artyklygy:** Go binary faýl öz-özüni işledýär, serwerde Go SDK gurnamaga gerek ýok! Bu ýeňil we çalt deploy prosesini üpjün edýär.