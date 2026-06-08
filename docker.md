# 📘 Základní dokumentace pro práci s Dockerem

## 🧩 1. Základní pojmy

### Image
Šablona obsahující aplikaci a její prostředí.

### Container
Běžící instance image.

### Dockerfile
Konfigurační soubor popisující, jak se má image vytvořit.

---

## 🐳 2. Práce s image

### Stažení image
```bash
    docker pull <image>
```

### Výpis dostupných image
```bash
    docker images
```

### Smazání image
```bash
    docker rmi <image>
```

### Build image z Dockerfile
```bash
    docker build -t <nazev> .
```

---

## 📦 3. Práce s kontejnery

### Spuštění kontejneru
```bash
    docker run <image>
```

### Spuštění s portem a názvem
```bash
    docker run -d -p 8080:80 --name webserver nginx
```

### Výpis běžících kontejnerů
```bash
    docker ps
```

### Výpis všech kontejnerů (včetně zastavených)
```bash
    docker ps -a
```

### Zastavení kontejneru
```bash
    docker stop <container>
```

### Smazání kontejneru
```bash
    docker rm <container>
```

---

## 🛠️ 4. Práce uvnitř kontejneru

### Interaktivní shell
```bash
    docker exec -it <container> /bin/bash
```

### Zobrazení logů
```bash
    docker logs <container>
```

---

## 🧱 5. Docker Compose

### Spuštění služeb
```bash
    docker compose up -d
```

### Zastavení služeb
```bash
    docker compose down
```

### Restart služeb
```bash
    docker compose restart
```

---

# 📚 6. Docker Compose – praktické příklady

## 6.1 Jednoduchý webserver (Nginx)
```dockerfile
    services:
      web:
        image: nginx:latest
        ports:
          - "8080:80"
        restart: unless-stopped
```

## 6.2 Web + databáze (Python + PostgreSQL)
```dockerfile
    services:
      web:
        build: .
        ports:
          - "5000:5000"
        depends_on:
          - db
        environment:
          - DATABASE_URL=postgres://user:pass@db:5432/appdb

      db:
        image: postgres:15
        environment:
          - POSTGRES_USER=user
          - POSTGRES_PASSWORD=pass
          - POSTGRES_DB=appdb
        volumes:
          - dbdata:/var/lib/postgresql/data

    volumes:
      dbdata:
```

## 6.3 Node.js aplikace s automatickým reloadem
```dockerfile
    services:
      app:
        image: node:20
        working_dir: /app
        volumes:
          - .:/app
        command: npm run dev
        ports:
          - "3000:3000"
```

## 6.4 Reverzní proxy (Traefik) + dvě služby
```dockerfile
    services:
      reverse-proxy:
        image: traefik:v3.0
        command:
          - "--providers.docker=true"
          - "--entrypoints.web.address=:80"
        ports:
          - "80:80"
        volumes:
          - /var/run/docker.sock:/var/run/docker.sock

      app1:
        image: nginx
        labels:
          - "traefik.http.routers.app1.rule=Host(`app1.local`)"

      app2:
        image: nginx
        labels:
          - "traefik.http.routers.app2.rule=Host(`app2.local`)"
```

## 6.5 Cloudflare Tunnel + web (častý IoT setup)
```dockerfile
    services:
      web:
        build: ./web
        ports:
          - "8080:8080"

      cloudflared:
        image: cloudflare/cloudflared:latest
        command: tunnel run
        environment:
          - TUNNEL_TOKEN=${TUNNEL_TOKEN}
        restart: unless-stopped
```

---

# 🧭 7. Docker Best Practices

## 7.1 Minimalizujte velikost image
- Používejte `alpine`, `slim` nebo `distroless` varianty.
- Odstraňujte build závislosti po instalaci.
- Používejte `.dockerignore` pro vyloučení nepotřebných souborů.

Příklad:
```dockerfile
    FROM python:3.10-slim
```

## 7.2 Používejte multi-stage buildy
- Oddělte build fázi od runtime.
- Výsledná image je menší a bezpečnější.

Příklad:
```dockerfile
    FROM node:20 AS build
    WORKDIR /app
    COPY . .
    RUN npm install && npm run build

    FROM nginx:alpine
    COPY --from=build /app/dist /usr/share/nginx/html
```

## 7.3 Nepoužívejte root uživatele
- Snižuje riziko kompromitace kontejneru.

Příklad:
```dockerfile
    RUN adduser --disabled-password appuser
    USER appuser
```

## 7.4 Definujte healthcheck
- Docker pozná, kdy je služba nefunkční.

Příklad:
```dockerfile
    HEALTHCHECK CMD curl -f http://localhost:8080/health || exit 1
```

## 7.5 Používejte konkrétní tagy, ne „latest“
- Zabráníte nečekaným změnám při pullu.

Příklad:
```dockerfile
    image: postgres:15.3
```

## 7.6 Logy posílejte na stdout/stderr
- Docker je pak může sbírat a spravovat.

## 7.7 Používejte volumes pro data
- Data přežijí restart i smazání kontejneru.

Příklad:
```dockerfile
    volumes:
      - dbdata:/var/lib/postgresql/data
```

## 7.8 Oddělujte konfiguraci od image
- Používejte environment proměnné nebo config soubory.

Příklad:
```dockerfile
    environment:
      - APP_ENV=production
```

## 7.9 Používejte restart policy
- Zajistí automatické obnovení služby.

Příklad:
```dockerfile
    restart: unless-stopped
```

## 7.10 Nikdy neukládejte tajné klíče do image
- Používejte:
  - environment proměnné
  - Docker secrets
  - Vault / SSM / Cloudflare Secrets

---

## 🔧 8. Užitečné příkazy

### Smazání všech nepoužívaných dat
```bash
    docker system prune -a
```

### Zobrazení informací o Dockeru
```bash
    docker info
```

### Zobrazení detailů o kontejneru
```bash
    docker inspect <container>
```

---

## 📝 9. Struktura ukázkového Dockerfile
```dockerfile
    FROM python:3.10-slim
    WORKDIR /app
    COPY requirements.txt .
    RUN pip install -r requirements.txt
    COPY . .
    CMD ["python", "main.py"]
```

---

## 🚀 10. Nejčastější scénáře

### Vývoj lokálně s bind mountem
```bash
    docker run -it -v $(pwd):/app python:3.10 bash
```

### Nasazení jednoduché webové aplikace
```bash
    docker run -d -p 80:80 nginx
```

---

## 💡 11. Tipy a doporučení
- Pojmenovávejte kontejnery (--name).
- Používejte tagy image (nginx:latest, python:3.10).
- Pravidelně čistěte nepoužívané image a kontejnery.
- Docker Compose používejte pro více služeb.
- Vždy používejte `restart: unless-stopped` pro dlouhodobé služby.
- Nepoužívejte `latest` tag.
- Logy posílejte na stdout/stderr.

---

## 🔗 12. Odkazy
- Dokumentace Dockeru: https://docs.docker.com/
- Docker Hub: https://hub.docker.com/
