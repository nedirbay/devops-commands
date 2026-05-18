# Java (Spring Boot) Deploy: JAR & Systemd Usuly

Bu gollanma, Java Spring Boot backend proýektlerini serwere deploy etmegi düşündirýär. Spring Boot proýektleri üçin JAR faýly kompilasiýa edilip, systemd bilen işledilýär.

## Talaplar

- **Lokal kompýuter:** Java JDK 17+ we Maven/Gradle.
- **Serwer:** Ubuntu/Debian we SSH girişi.
- **Java Runtime:** Serwerde JRE/JDK gerek (JAR faýly işletmek üçin).

---

## 1-nji ädim: Serweri Taýýarlamak (Bir gezeklik)

```bash
# Serwere girmek
ssh root@senin_serwer_ip_adressin

# Sistema paketlerini güncellemek
sudo apt update

# Java JRE/JDK gurnamak (OpenJDK 17 LTS)
sudo apt install -y openjdk-17-jdk

# Java wersiýasyny barlamak
java -version

# Nginx gurnamak (reverse proxy üçin)
sudo apt install -y nginx

# Proýekt üçin bukja döretmek
sudo mkdir -p /var/www/proyekt_ady
sudo chown -R $USER:$USER /var/www/proyekt_ady
```

---

## 2-nji ädim: Lokalda JAR Kompilasiýa Etmek

Spring Boot proýektiňizi lokal kompýuteriňizde kompilasiýa ediň:

### Maven ulanýan bolsaňyz:

```bash
# Proýekt bukjasyna baryň
cd /path/to/proyekt_ady

# JAR faýly döretmek
./mvnw clean package

# ýa-da (Maven global gurnaly bolsa)
mvn clean package

# Production üçin (testleri geçirmek)
./mvnw clean package -DskipTests

# JAR faýly şu bukjada bolar:
# target/proyekt-ady-0.0.1-SNAPSHOT.jar
```

### Gradle ulanýan bolsaňyz:

```bash
# Proýekt bukjasyna baryň
cd /path/to/proyekt_ady

# JAR faýly döretmek
./gradlew build

# Production üçin (testleri geçirmek)
./gradlew build -x test

# JAR faýly şu bukjada bolar:
# build/libs/proyekt-ady-0.0.1-SNAPSHOT.jar
```

---

## 3-nji ädim: JAR Faýlyny Serwere Ugratmak

```bash
# Maven üçin
scp target/proyekt-ady-0.0.1-SNAPSHOT.jar root@senin_serwer_ip:/var/www/proyekt_ady/app.jar

# Gradle üçin
scp build/libs/proyekt-ady-0.0.1-SNAPSHOT.jar root@senin_serwer_ip:/var/www/proyekt_ady/app.jar

# Eger konfigurasiýa faýllary bar bolsa (application.properties, application.yml)
scp src/main/resources/application-prod.yml root@senin_serwer_ip:/var/www/proyekt_ady/
```

---

## 4-nji ädim: Systemd Service döretmek

Systemd serwis dörediň, şeýlelikde Spring Boot aplikasiýasy awtomatik başlasyn:

```bash
sudo nano /etc/systemd/system/proyekt_ady.service
```

Aşakdaky mazmuny ýazyň:

```ini
[Unit]
Description=Spring Boot Application - proyekt_ady
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/var/www/proyekt_ady
ExecStart=/usr/bin/java -jar /var/www/proyekt_ady/app.jar
Restart=on-failure
RestartSec=10

# Environment variables
Environment=SPRING_PROFILES_ACTIVE=production
Environment=SERVER_PORT=8080
Environment=JAVA_OPTS="-Xms512m -Xmx1024m"

# Memory ölçeg goýmak (systemd)
MemoryMax=1G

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

## 5-nji ädim: Nginx Reverse Proxy Konfigurasiýasy

```bash
sudo nano /etc/nginx/sites-available/proyekt_ady
```

Aşakdaky sazlamany ýazyň:

```nginx
server {
    listen 80;
    server_name senin-domen-adyn.com; # Domen ýok bolsa IP goýuň

    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;

        # File upload ölçegi (zerur bolsa)
        client_max_body_size 50M;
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

## 6-nji ädim: Awtomatlaşdyrmak (Deploy Script)

**Faýl: `deploy.sh`**

```bash
#!/bin/bash

# Serwer maglumatlary (Muny üýtgediň)
USER="root"
HOST="senin_serwer_ip"
DIR="/var/www/proyekt_ady"
SERVICE="proyekt_ady"
JAR_NAME="app.jar"

echo "🔨 JAR kompilasiýa edilýär..."
./mvnw clean package -DskipTests

echo "🚀 JAR serwere iberilýär..."
scp target/*.jar $USER@$HOST:$DIR/$JAR_NAME

echo "🔄 Serwis täzelenýär..."
ssh $USER@$HOST << 'EOF'
sudo systemctl restart proyekt_ady
EOF

echo "✅ Deploy tamamlandy!"
```

Gradle üçin:

```bash
#!/bin/bash

echo "🔨 JAR kompilasiýa edilýär..."
./gradlew build -x test

echo "🚀 JAR serwere iberilýär..."
scp build/libs/*.jar $USER@$HOST:$DIR/$JAR_NAME

echo "🔄 Serwis täzelenýär..."
ssh $USER@$HOST << 'EOF'
sudo systemctl restart proyekt_ady
EOF

echo "✅ Deploy tamamlandy!"
```

Her täzelik üçin:

```bash
sh deploy.sh
```

---

## Goşmaça: Application Properties (Production)

```yaml
# application-prod.yml
spring:
  profiles:
    active: production
  datasource:
    url: jdbc:postgresql://localhost:5432/db_name
    username: db_user
    password: db_password
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false

server:
  port: 8080
  error:
    include-stacktrace: never

logging:
  level:
    root: WARN
    com.yourpackage: INFO
  file:
    name: /var/log/proyekt_ady/application.log
```

---

## Goşmaça: Database (PostgreSQL) gurmak

```bash
# PostgreSQL gurnamak
sudo apt install postgresql postgresql-contrib -y

# Database döretmek
sudo -u postgres psql
CREATE DATABASE db_name;
CREATE USER db_user WITH PASSWORD 'db_password';
GRANT ALL PRIVILEGES ON DATABASE db_name TO db_user;
\q

# PostgreSQL servisini işe girizmek
sudo systemctl enable postgresql
sudo systemctl start postgresql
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

## Goşmaça: JVM Memory Sazlamasy

```bash
# systemd serwis faýlynda
ExecStart=/usr/bin/java -Xms512m -Xmx1024m -XX:+UseG1GC -jar /var/www/proyekt_ady/app.jar

# Eger has köp memory gerek bolsa
ExecStart=/usr/bin/java -Xms1g -Xmx2g -XX:+UseG1GC -jar /var/www/proyekt_ady/app.jar
```

---

## Goşmaça: Health Check we Actuator

Spring Boot Actuator ulanyp health check:

```yaml
# application-prod.yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: never
```

```nginx
# Nginx health check
location /actuator/health {
    proxy_pass http://localhost:8080/actuator/health;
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

# Loglary soňky 100 setir görmek
sudo journalctl -u proyekt_ady -n 100
```

---

## Goşmaça: Log Rotation

```bash
# Log rotation sazlamak
sudo nano /etc/logrotate.d/proyekt_ady
```

```
/var/log/proyekt_ady/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 www-data www-data
}
```

---

### Gysgaça Jemleme

1. Java JDK serwerde gurnalýar.
2. Spring Boot JAR faýly lokal kompýuterde döredilýär.
3. JAR faýly serwere iberilýär.
4. Systemd serwis döredilýär we JAR işledilýär.
5. Nginx reverse proxy hökmünde ulanylýar.
6. Deploy script bilen ädimleri awtomatlaşdyrmak bolýar.

**Spring Boot-ň artyklygy:** JAR faýly özüňde hemme dependency-leri saklaýar, daşary gural gerek däl!