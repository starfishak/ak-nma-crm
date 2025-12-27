# Twenty CRM DigitalOcean Droplet Backup

This repository contains a full backup of the Twenty CRM instance for Natural Medicine Alaska.

## Backup Details

- **Backup Date:** December 27, 2025
- **Original Server:** 146.190.168.76
- **Domain:** action.naturalmedicinealaska.com
- **Twenty CRM Version:** v1.7.7

## Backup Contents

The backup archive `twenty-crm-backup-20251227-105555.tar.gz` contains:

```
twenty-backup/
├── config/                     # Configuration files
│   ├── docker-compose.yml      # Docker Compose configuration
│   ├── .env                    # Environment variables (contains secrets)
│   ├── nginx/                  # Nginx configuration
│   │   └── conf.d/
│   │       └── twenty.conf     # Nginx reverse proxy config
│   └── certbot/                # SSL certificate config
├── postgres_full_dump.sql      # Full PostgreSQL database dump
└── volumes/
    ├── twenty_db-data.tar.gz          # PostgreSQL data volume
    └── twenty_server-local-data.tar.gz # Server local storage volume
```

## Restoration Guide

### Prerequisites

1. A fresh DigitalOcean droplet (Ubuntu 22.04+ recommended)
2. Docker and Docker Compose installed
3. Domain DNS pointing to the new droplet IP

### Step 1: Provision a New Droplet

1. Create a new DigitalOcean droplet:
   - Image: Ubuntu 22.04 LTS
   - Size: Minimum 2GB RAM / 1 vCPU (Basic $12/month recommended)
   - Region: Choose closest to your users
   - Add your SSH key

2. Update DNS A record for `action.naturalmedicinealaska.com` to point to new droplet IP

### Step 2: Install Docker

SSH into the droplet and run:

```bash
ssh root@<NEW_DROPLET_IP>

# Update system
apt update && apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# Install Docker Compose plugin
apt install docker-compose-plugin -y

# Verify installation
docker --version
docker compose version
```

### Step 3: Transfer and Extract Backup

From your local machine:

```bash
# Transfer the backup
scp twenty-crm-backup-20251227-105555.tar.gz root@<NEW_DROPLET_IP>:/root/

# SSH into the droplet
ssh root@<NEW_DROPLET_IP>

# Extract the backup
cd /root
tar xzf twenty-crm-backup-20251227-105555.tar.gz

# Move config to the expected location
mkdir -p /root/apps
mv twenty-backup/config /root/apps/twenty
```

### Step 4: Restore Docker Volumes

```bash
cd /root/apps/twenty

# Create and start the database container first
docker compose up -d db

# Wait for postgres to be healthy
docker compose exec db pg_isready -U postgres
# Repeat until it returns "accepting connections"

# Stop the db to restore data
docker compose down

# Restore the database volume
docker run --rm -v twenty_db-data:/data -v /root/twenty-backup/volumes:/backup alpine sh -c "rm -rf /data/* && tar xzf /backup/twenty_db-data.tar.gz -C /data"

# Restore the server local storage volume
docker run --rm -v twenty_server-local-data:/data -v /root/twenty-backup/volumes:/backup alpine sh -c "rm -rf /data/* && tar xzf /backup/twenty_server-local-data.tar.gz -C /data"
```

### Step 5: Update Configuration (if needed)

If the domain or IP has changed, update the `.env` file:

```bash
nano /root/apps/twenty/.env
# Update SERVER_URL if domain changed
```

### Step 6: Set Up SSL Certificates

Before starting with SSL, temporarily modify nginx config for initial certificate:

```bash
# Create a temporary nginx config for certificate generation
cat > /root/apps/twenty/nginx/conf.d/twenty.conf << 'EOF'
server {
    listen 80;
    server_name action.naturalmedicinealaska.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        proxy_pass http://server:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
EOF
```

Start the services and generate certificates:

```bash
cd /root/apps/twenty

# Start all services
docker compose up -d

# Wait for services to be healthy
docker compose ps

# Generate SSL certificate (replace email)
docker compose exec certbot certbot certonly --webroot \
    --webroot-path=/var/www/certbot \
    -d action.naturalmedicinealaska.com \
    --email your-email@example.com \
    --agree-tos \
    --no-eff-email
```

Now restore the full nginx config with SSL:

```bash
cat > /root/apps/twenty/nginx/conf.d/twenty.conf << 'EOF'
server {
    listen 80;
    server_name action.naturalmedicinealaska.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl http2;
    server_name action.naturalmedicinealaska.com;

    ssl_certificate /etc/letsencrypt/live/action.naturalmedicinealaska.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/action.naturalmedicinealaska.com/privkey.pem;

    client_max_body_size 100M;

    location / {
        proxy_pass http://server:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
EOF

# Reload nginx
docker compose exec nginx nginx -s reload
```

### Step 7: Verify the Installation

1. Check all containers are running:
   ```bash
   docker compose ps
   ```

2. Check logs for errors:
   ```bash
   docker compose logs -f
   ```

3. Visit https://action.naturalmedicinealaska.com in your browser

## Alternative: Restore Database from SQL Dump

If the volume restore doesn't work, you can restore from the SQL dump:

```bash
cd /root/apps/twenty

# Start only the database
docker compose up -d db

# Wait for it to be healthy
sleep 10

# Restore from SQL dump
cat /root/twenty-backup/postgres_full_dump.sql | docker compose exec -T db psql -U postgres

# Start remaining services
docker compose up -d
```

## Maintenance Commands

### View logs
```bash
cd /root/apps/twenty
docker compose logs -f                    # All services
docker compose logs -f server             # Just the server
docker compose logs -f db                 # Just the database
```

### Restart services
```bash
docker compose restart
```

### Update Twenty CRM
```bash
# Edit .env and update TAG to new version
nano .env
# Change TAG=v1.7.7 to TAG=v1.8.0 (or latest)

# Pull and restart
docker compose pull
docker compose up -d
```

### Create a new backup
```bash
mkdir -p /tmp/backup

# Backup database
docker compose exec db pg_dumpall -U postgres > /tmp/backup/postgres_dump.sql

# Backup volumes
docker run --rm -v twenty_db-data:/data -v /tmp/backup:/backup alpine tar czf /backup/db-data.tar.gz -C /data .
docker run --rm -v twenty_server-local-data:/data -v /tmp/backup:/backup alpine tar czf /backup/server-data.tar.gz -C /data .

# Backup config
cp -r /root/apps/twenty /tmp/backup/config

# Create archive
cd /tmp && tar czf twenty-backup-$(date +%Y%m%d).tar.gz backup/
```

## Security Notes

- The `.env` file contains sensitive secrets (APP_SECRET, database passwords)
- Keep this repository private
- Rotate secrets after restoration if there's any concern of compromise
- The original PG_DATABASE_PASSWORD and APP_SECRET are included in the backup

## Support

- Twenty CRM Documentation: https://docs.twenty.com
- Twenty CRM GitHub: https://github.com/twentyhq/twenty
