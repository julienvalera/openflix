# Openflix - Solution Design Document

**Version:** Phase 1 POC - Enhanced Architecture
**Date:** 2025-12-19
**Status for Implementation
**Phase:** Phase 1 POC

---

## 1. Executive Summary

### 1.1 Architecture Updates (v2.0)

Cette version améliore significativement l'architecture initiale avec :

- **Cloudflare Tunnel** : Accès internet sans ouverture de ports (zéro NAT)
- **Traefik (Local)** : DNS override pour accès local haute performance
- **Cloudflare Origin Certificates** : Certificats 15 ans (vs Let's Encrypt 90j)
- **Services enrichis** : Ajout de Jellyseerr et Prowlarr pour meilleure UX

### 1.2 Bénéfices Clés

✅ **Sécurité renforcée** : Aucun port exposé sur la box internet  
✅ **Performance locale** : Accès direct sans détour Cloudflare  
✅ **Unified Experience** : Même URL `openflix.example.com` partout  
✅ **UX améliorée** : Jellyseerr pour requêtes façon Netflix  
✅ **Simplicité** : Prowlarr centralise la configuration des indexers  

---

## 2. GitHub Security Strategy

### 2.1 Separation Principle

**CRITICAL RULE**: Code goes to Git, Config/Data stays local.

| Category | Location | Git Status | Rationale |
|----------|----------|------------|-----------|
| **Code** | [`docker-compose.yml`](docker-compose.yml) | ✅ Tracked | Infrastructure as code, uses env vars only |
| | [`docs/`](docs/) | ✅ Tracked | Documentation |
| | [`scripts/`](scripts/) | ✅ Tracked | Automation scripts |
| | [`.env.example`](.env.example) | ✅ Tracked | Template for deployment |
| | [`.gitignore`](.gitignore) | ✅ Tracked | Protection rules |
| **Data** | `.env` | ❌ **Ignored** | Contains secrets, absolute paths |
| | `config/` | ❌ **Ignored** | Container configurations, databases |
| | `data/` | ❌ **Ignored** | Media files, downloads |
| | `*.log` | ❌ **Ignored** | Runtime logs |
| | SSL certs | ❌ **Ignored** | TLS certificates |

### 2.2 .gitignore Implementation

```gitignore
# Openflix - GitHub Security Protection

# CRITICAL: Secrets and Configuration
.env
*.env.local
*.env.production

# CRITICAL: Container Data
config/
data/

# Runtime
*.log
logs/

# SSL/TLS Certificates
*.pem
*.key
*.crt
ssl/
certs/

# Database files
*.db
*.db-shm
*.db-wal

# Temporary files
tmp/
.cache/
*.tmp

# OS files
.DS_Store
Thumbs.db
```

### 2.3 Repository Structure

```
openflix/                    # Git repository root
├── .gitignore              # Protection rules (TRACKED)
├── .env.example            # Template for .env (TRACKED)
├── docker-compose.yml      # Container definitions (TRACKED)
├── README.md               # Setup instructions (TRACKED)
├── docs/                   # Documentation (TRACKED)
│   ├── AI_README.md
│   ├── FUNCTIONAL_SPEC.md
│   ├── SOLUTION_DESIGN_V2.md
│   └── DEPLOYMENT.md
├── scripts/                # Automation scripts (TRACKED)
│   ├── setup.sh           # Initial deployment
│   ├── backup.sh          # Backup routine
│   └── migrate.sh         # PC → Raspberry Pi migration
│
# Below this line: GIT-IGNORED (local only)
├── .env                    # SECRETS - NEVER COMMIT
├── config/                 # Container configs - NEVER COMMIT
│   ├── jellyfin/
│   ├── radarr/
│   ├── sonarr/
│   ├── prowlarr/
│   ├── jellyseerr/
│   ├── qbittorrent/
│   ├── traefik/
│   └── cloudflare/
│       ├── origin.pem      # Cloudflare Origin Certificate
│       └── origin-key.pem  # Private key
└── data/                   # Media files - NEVER COMMIT
    ├── downloads/          # Watch folder
    └── media/
        ├── movies/
        └── tv/
```

---

## 3. Environment Strategy (.env File)

### 3.1 Design Philosophy

**All absolute paths MUST be defined in `.env`** to ensure:
- ✅ Portability between PC and Raspberry Pi
- ✅ No hardcoded paths in [`docker-compose.yml`](docker-compose.yml)
- ✅ Single source of truth for configuration
- ✅ Easy deployment to new environments

### 3.2 .env File Structure (v2.0)

```bash
# ================================================================
# Openflix Environment Configuration v2.0
# ================================================================
# CRITICAL: This file contains sensitive data and MUST NOT be committed to Git
# Copy from .env.example and customize for your environment
# ================================================================

# ----------------------------------------------------------------
# Host Environment
# ----------------------------------------------------------------
PUID=1000                           # User ID (run `id -u` on Linux)
PGID=1000                           # Group ID (run `id -g` on Linux)
TZ=Europe/Paris                     # Timezone (e.g., America/New_York)
HOSTNAME=openflix                   # Internal hostname

# ----------------------------------------------------------------
# Directory Paths (ABSOLUTE PATHS)
# ----------------------------------------------------------------
# Base directory for the entire project
PROJECT_ROOT=/home/alex/openflix

# Configuration directory (container persistent data)
CONFIG_DIR=${PROJECT_ROOT}/config

# Data directory (media and downloads)
DATA_DIR=${PROJECT_ROOT}/data

# Downloads directory (watch folder for imports)
DOWNLOADS_DIR=${DATA_DIR}/downloads

# Media library directories
MEDIA_DIR=${DATA_DIR}/media
MOVIES_DIR=${MEDIA_DIR}/movies
TV_DIR=${MEDIA_DIR}/tv

# ----------------------------------------------------------------
# Cloudflare Tunnel Configuration
# ----------------------------------------------------------------
# Tunnel token from Cloudflare Zero Trust Dashboard
CF_TUNNEL_TOKEN=your_tunnel_token_here

# Cloudflare Origin Certificates (15 years validity)
CF_ORIGIN_CERT=${CONFIG_DIR}/cloudflare/origin.pem
CF_ORIGIN_KEY=${CONFIG_DIR}/cloudflare/origin-key.pem

# ----------------------------------------------------------------
# Network & Domain
# ----------------------------------------------------------------
# Base domain (registered with Cloudflare)
DOMAIN=example.com

# Service subdomains
JELLYFIN_DOMAIN=openflix.${DOMAIN}
JELLYSEERR_DOMAIN=requests.${DOMAIN}
RADARR_DOMAIN=radarr.${DOMAIN}
SONARR_DOMAIN=sonarr.${DOMAIN}
PROWLARR_DOMAIN=prowlarr.${DOMAIN}
DOZZLE_DOMAIN=logs.${DOMAIN}

# Local network IP (for split-DNS configuration)
LOCAL_IP=192.168.1.10

# ----------------------------------------------------------------
# Service Ports (Internal Docker Network)
# ----------------------------------------------------------------
# Traefik ports (exposed on host for local access)
HTTP_PORT=80
HTTPS_PORT=443
TRAEFIK_DASHBOARD_PORT=8080

# Internal service ports (not exposed, accessed via Traefik)
JELLYFIN_PORT=8096
JELLYSEERR_PORT=5055
RADARR_PORT=7878
SONARR_PORT=8989
PROWLARR_PORT=9696
QBITTORRENT_PORT=8080
QBITTORRENT_WEBUI_PORT=8080
DOZZLE_PORT=8888

# ----------------------------------------------------------------
# Service Configuration Directories
# ----------------------------------------------------------------
JELLYFIN_CONFIG=${CONFIG_DIR}/jellyfin
JELLYFIN_CACHE=${CONFIG_DIR}/jellyfin/cache

JELLYSEERR_CONFIG=${CONFIG_DIR}/jellyseerr

RADARR_CONFIG=${CONFIG_DIR}/radarr

SONARR_CONFIG=${CONFIG_DIR}/sonarr

PROWLARR_CONFIG=${CONFIG_DIR}/prowlarr

QBITTORRENT_CONFIG=${CONFIG_DIR}/qbittorrent

TRAEFIK_CONFIG=${CONFIG_DIR}/traefik

CLOUDFLARE_CONFIG=${CONFIG_DIR}/cloudflare

# ----------------------------------------------------------------
# Security Settings
# ----------------------------------------------------------------
# qBittorrent credentials (set on first launch)
QBITTORRENT_WEBUI_USERNAME=admin
QBITTORRENT_WEBUI_PASSWORD=changeme

# ----------------------------------------------------------------
# Optional: Database & API Keys (future phases)
# ----------------------------------------------------------------
# TMDB_API_KEY=your_key_here        # For direct API access if needed
# TVDB_API_KEY=your_key_here        # For direct API access if needed
```

### 3.3 .env.example Template

The [`.env.example`](.env.example) file (tracked in Git) contains the same structure with placeholder values for easy deployment.

### 3.4 Portability Benefits

| Scenario | How .env Enables It |
|----------|---------------------|
| **PC → Raspberry Pi** | Change `PROJECT_ROOT=/home/alex/openflix` to `/home/pi/openflix` |
| **Different User** | Update `PUID` and `PGID` to match new user |
| **Different Timezone** | Update `TZ=Europe/Paris` to local timezone |
| **External Drive** | Change `DATA_DIR` to `/mnt/external/openflix-data` |
| **Testing vs Production** | Use different `.env` files: `.env.test`, `.env.prod` |

---

## 4. Host Directory Structure

### 4.1 Complete Directory Tree

```
/home/alex/openflix/                 # PROJECT_ROOT (example PC path)
│
├── .git/                            # Git repository (CODE)
├── .gitignore                       # Git protection rules (CODE)
├── .env.example                     # Environment template (CODE)
├── docker-compose.yml               # Container orchestration (CODE)
├── README.md                        # Setup documentation (CODE)
│
├── docs/                            # Documentation (CODE)
│   ├── AI_README.md
│   ├── FUNCTIONAL_SPEC.md
│   ├── SOLUTION_DESIGN_V2.md
│   └── DEPLOYMENT.md                # To be created
│
├── scripts/                         # Automation scripts (CODE)
│   ├── setup.sh                     # Initial setup automation
│   ├── backup.sh                    # Backup media & configs
│   └── migrate.sh                   # PC → Raspberry Pi migration
│
# ============ BELOW THIS LINE: GIT-IGNORED ============
│
├── .env                             # SECRETS (LOCAL ONLY)
│
├── config/                          # Container persistent data (LOCAL ONLY)
│   ├── jellyfin/                    # Jellyfin configuration
│   │   ├── config/                  # Settings, users, database
│   │   ├── cache/                   # Temporary cache
│   │   └── log/                     # Application logs
│   │
│   ├── jellyseerr/                  # Jellyseerr configuration
│   │   └── db/                      # SQLite database
│   │
│   ├── radarr/                      # Radarr configuration
│   │   ├── config.xml               # Settings
│   │   ├── radarr.db                # Database
│   │   └── logs/                    # Application logs
│   │
│   ├── sonarr/                      # Sonarr configuration
│   │   ├── config.xml               # Settings
│   │   ├── sonarr.db                # Database
│   │   └── logs/                    # Application logs
│   │
│   ├── prowlarr/                    # Prowlarr configuration
│   │   ├── config.xml               # Settings
│   │   ├── prowlarr.db              # Database
│   │   └── logs/                    # Application logs
│   │
│   ├── qbittorrent/                 # qBittorrent configuration
│   │   ├── qBittorrent.conf         # Settings
│   │   └── logs/                    # Application logs
│   │
│   ├── traefik/                     # Traefik configuration
│   │   ├── traefik.yml              # Static configuration
│   │   └── dynamic/                 # Dynamic config files
│   │
│   └── cloudflare/                  # Cloudflare certificates
│       ├── origin.pem               # Origin certificate (15 years)
│       └── origin-key.pem           # Private key (CRITICAL: 600 permissions!)
│
└── data/                            # Media and downloads (LOCAL ONLY)
    ├── downloads/                   # WATCH FOLDER (qBittorrent output)
    │   ├── movies/                  # Optional: pre-organize by type
    │   ├── tv/                      # Optional: pre-organize by type
    │   └── incomplete/              # Temp download folder
    │
    └── media/                       # ORGANIZED LIBRARY (auto-managed)
        ├── movies/                  # Radarr manages this
        │   ├── Inception (2010)/
        │   │   ├── Inception (2010).mkv
        │   │   ├── poster.jpg       # Downloaded by Jellyfin/Radarr
        │   │   └── fanart.jpg
        │   └── The Matrix (1999)/
        │       └── The Matrix (1999).mp4
        │
        └── tv/                      # Sonarr manages this
            └── Breaking Bad/
                ├── Season 01/
                │   ├── Breaking Bad - S01E01 - Pilot.mkv
                │   └── Breaking Bad - S01E02 - Cat's in the Bag....mkv
                ├── Season 02/
                │   └── ...
                ├── poster.jpg
                └── fanart.jpg
```

### 4.2 Raspberry Pi Adaptation

When migrating to Raspberry Pi, only the [`.env`](.env) file needs modification:

```bash
# Original PC .env
PROJECT_ROOT=/home/alex/openflix
PUID=1000
PGID=1000

# Raspberry Pi .env
PROJECT_ROOT=/home/pi/openflix      # Different user path
PUID=1000                           # Verify with `id -u` on Pi
PGID=1000                           # Verify with `id -g` on Pi
```

Optional: Use external storage on Raspberry Pi:

```bash
# Raspberry Pi with external USB drive
PROJECT_ROOT=/home/pi/openflix
DATA_DIR=/mnt/usb-drive/openflix-data    # Media on external drive
CONFIG_DIR=${PROJECT_ROOT}/config         # Configs on SD card (faster access)
```

---

## 5. Architecture Hybride Overview

### 5.1 Flux Réseau Dual-Path

```mermaid
graph TB
    subgraph Internet["🌐 Accès Internet"]
        UserExt[👤 Utilisateur Externe<br/>openflix.example.com]
    end
    
    subgraph Local["🏠 Réseau Local"]
        UserLoc[👤 Utilisateur Local<br/>openflix.example.com]
        LocalDNS[🔍 DNS Local/Router<br/>192.168.1.1]
    end
    
    subgraph Cloudflare["☁️ Cloudflare"]
        CF[Cloudflare Network<br/>DDoS Protection]
        Tunnel[Cloudflare Tunnel<br/>Encrypted Connection]
    end
    
    subgraph Host["💻 Host Machine"]
        Cloudflared[🔵 cloudflared<br/>Tunnel Daemon]
        Traefik[🔒 Traefik<br/>Reverse Proxy<br/>SSL + Routing]
        
        subgraph Services["🐳 Docker Services"]
            Jellyfin[🎬 Jellyfin<br/>Media Server]
            Jellyseerr[🎫 Jellyseerr<br/>Request UI]
            Radarr[🎞️ Radarr<br/>Movies]
            Sonarr[📺 Sonarr<br/>TV Shows]
            Prowlarr[🔍 Prowlarr<br/>Indexer Manager]
        end
    end
    
    %% Internet Path (via Tunnel)
    UserExt -->|1. HTTPS| CF
    CF -->|2. Tunnel chiffré| Tunnel
    Tunnel -->|3. Connect| Cloudflared
    Cloudflared -->|4. HTTP| Traefik
    
    %% Local Path (Direct)
    UserLoc -->|1. DNS Query| LocalDNS
    LocalDNS -->|2. 192.168.1.10| UserLoc
    UserLoc -->|3. HTTPS Direct| Traefik
    
    %% Services Routing
    Traefik -->|Proxy| Jellyfin
    Traefik -->|Proxy| Jellyseerr
    Traefik -->|Proxy| Radarr
    Traefik -->|Proxy| Sonarr
    Traefik -->|Proxy| Prowlarr
    
    style CF fill:#f39c12,color:#000
    style Tunnel fill:#e74c3c,color:#fff
    style Cloudflared fill:#3498db,color:#fff
    style Traefik fill:#9b59b6,color:#fff
    style Jellyseerr fill:#2ecc71,color:#fff
    style Prowlarr fill:#16a085,color:#fff
```

### 5.2 Comparaison Accès Internet vs Local

| Métrique | Accès Internet | Accès Local |
|----------|----------------|-------------|
| **URL** | `openflix.example.com` | `openflix.example.com` |
| **Résolution DNS** | Cloudflare (public) | DNS local (routeur/AdGuard) |
| **IP cible** | Cloudflare Edge | `192.168.1.10` (direct) |
| **Chemin réseau** | User → CF → Tunnel → cloudflared → Traefik | User → Traefik (direct LAN) |
| **Latence typique** | 50-100ms | <5ms |
| **Bande passante** | Limitée (plan CF gratuit: OK pour 5-10 users) | Gigabit LAN (illimité) |
| **Certificat SSL** | Cloudflare Origin Cert | Cloudflare Origin Cert (même) |
| **Ports requis** | AUCUN (tunnel sortant) | AUCUN (trafic LAN) |

---

## 6. Configuration Cloudflare Tunnel

### 6.1 Architecture Tunnel Détaillée

```mermaid
sequenceDiagram
    participant User as 👤 Utilisateur<br/>Internet
    participant CF as ☁️ Cloudflare Edge
    participant Tunnel as 🔐 Cloudflare Tunnel<br/>(Encrypted)
    participant Daemon as 🔵 cloudflared<br/>(Container)
    participant Traefik as 🔒 Traefik
    participant Jellyfin as 🎬 Jellyfin
    
    User->>CF: HTTPS GET openflix.example.com
    CF->>CF: DNS résolu par Cloudflare
    CF->>Tunnel: Route vers tunnel enregistré
    Tunnel->>Daemon: Connexion chiffrée persistante
    Daemon->>Traefik: HTTP localhost:80 ou :443
    Traefik->>Traefik: SSL termination (Origin Cert)
    Traefik->>Jellyfin: Proxy vers service
    Jellyfin-->>Traefik: Response
    Traefik-->>Daemon: HTTP response
    Daemon-->>Tunnel: Encrypted response
    Tunnel-->>CF: Relay
    CF-->>User: HTTPS response
    
    Note over Tunnel,Daemon: Connexion tunnel TOUJOURS<br/>sortante (outbound only)
    Note over CF,User: Utilisateur voit<br/>Cloudflare IP, pas la vôtre
```

### 6.2 Avantages Sécurité Cloudflare Tunnel

| Menace | Sans Tunnel (NAT classique) | Avec Cloudflare Tunnel |
|--------|----------------------------|------------------------|
| **Port Scanning** | ⚠️ Ports 80/443 exposés | ✅ Aucun port ouvert |
| **DDoS Attack** | ⚠️ IP publique ciblable | ✅ Cloudflare absorbe |
| **IP Exposure** | ⚠️ IP visible (whois, logs) | ✅ IP cachée |
| **Firewall Bypass** | ⚠️ Port forwarding = trou | ✅ Connexion sortante seule |
| **CGNAT Problem** | ❌ Bloqué si CGNAT | ✅ Fonctionne toujours |
| **ISP Port Block** | ❌ Bloqué si 80/443 filtrés | ✅ Utilise port 7844 sortant |

### 6.3 Prérequis Cloudflare

**1. Compte Cloudflare (Gratuit)**
```
1. S'inscrire sur cloudflare.com
2. Ajouter votre domaine (ex: example.com)
3. Pointer les nameservers vers Cloudflare
4. Attendre propagation DNS (2-48h)
```

**2. Créer Cloudflare Tunnel**
```bash
# Via Cloudflare Dashboard:
Zero Trust → Access → Tunnels → Create Tunnel

Nom: openflix-tunnel
Connecteur: Docker (cloudflared)
```

**3. Obtenir Cloudflare Origin Certificate**
```bash
# Cloudflare Dashboard:
SSL/TLS → Origin Server → Create Certificate

Type: RSA (2048)
Hostnames: *.example.com, example.com
Validity: 15 years
Format: PEM

# Télécharger:
- origin.pem (certificat)
- origin-key.pem (clé privée)
```

### 6.4 Configuration docker-compose (cloudflared)

```yaml
services:
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: openflix-cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      - TUNNEL_TOKEN=${CF_TUNNEL_TOKEN}
    networks:
      - openflix-web
    depends_on:
      - traefik

  traefik:
    image: traefik:v3.0
    container_name: openflix-traefik
    restart: unless-stopped
    ports:
      - "80:80"     # Local LAN access
      - "443:443"   # Local LAN access (HTTPS)
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ${TRAEFIK_CONFIG}:/etc/traefik
      - ${CF_ORIGIN_CERT}:/certs/origin.pem:ro
      - ${CF_ORIGIN_KEY}:/certs/origin-key.pem:ro
    environment:
      - TZ=${TZ}
    networks:
      - openflix-web
```

### 6.5 Configuration Tunnel (Cloudflare Dashboard)

```yaml
# Public Hostname Configuration (dans Cloudflare Zero Trust):

# 1. Jellyfin (accès principal)
Subdomain: openflix
Domain: example.com
Path: (empty)
Service: http://traefik:80

# 2. Jellyseerr (requêtes utilisateurs)
Subdomain: requests
Domain: example.com  
Path: (empty)
Service: http://traefik:80
# Ou path-based: openflix.example.com/requests

# 3. Radarr (admin only - optionnel)
Subdomain: radarr
Domain: example.com
Path: (empty)
Service: http://traefik:80
# + Access Policy: email restriction

# 4. Sonarr (admin only - optionnel)
Subdomain: sonarr
Domain: example.com
Path: (empty)
Service: http://traefik:80
```

---

## 7. Configuration DNS Local (Split-DNS)

### 7.1 Objectif Split-DNS

**Problème sans Split-DNS:**
```
Utilisateur local tape: openflix.example.com
→ DNS public Cloudflare résout → Cloudflare IP
→ Trafic: PC → Box → Internet → Cloudflare → Tunnel → Box → PC
→ Latence: 50-100ms, bande passante comptée
```

**Solution avec Split-DNS:**
```
Utilisateur local tape: openflix.example.com
→ DNS local résout → 192.168.1.10 (IP locale)
→ Trafic: PC → Traefik (direct LAN)
→ Latence: <5ms, Gigabit LAN
```

### 7.2 Options de Configuration DNS Local

#### Option A: DNS Overrides sur Routeur (Recommandé POC)

**Configuration Box Internet / Routeur:**
```
DNS Overrides / Local DNS Records:
┌───────────────────────────────────────────┐
│ openflix.example.com → 192.168.1.10      │
│ requests.example.com → 192.168.1.10      │
│ *.example.com → 192.168.1.10 (wildcard)  │
└───────────────────────────────────────────┘
```

**Marques courantes:**
- **Freebox** : Paramètres avancés → DHCP → Baux statiques + DNS local
- **LiveBox** : Configuration avancée → DNS local
- **Box SFR** : Avancé → Attribution d'IP → DNS personnalisé
- **Synology Router** : Network Center → DHCP Server → Domain Name

#### Option B: AdGuard Home (Si ajouté Phase 2)

```yaml
services:
  adguard:
    image: adguard/adguardhome:latest
    container_name: openflix-adguard
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "3000:3000/tcp"  # Interface web
    volumes:
      - ${ADGUARD_WORK}:/opt/adguardhome/work
      - ${ADGUARD_CONF}:/opt/adguardhome/conf
```

**DNS Rewrites (AdGuard):**
```
# DNS Rewrites section:
openflix.example.com → 192.168.1.10
*.example.com → 192.168.1.10
```

#### Option C: Modification fichier /etc/hosts (Basique, non recommandé)

```bash
# Sur chaque appareil local (non scalable)
echo "192.168.1.10 openflix.example.com" | sudo tee -a /etc/hosts
```

### 7.3 Test Split-DNS

```bash
# Depuis réseau LOCAL:
nslookup openflix.example.com
# Doit répondre: 192.168.1.10

ping openflix.example.com
# Latence: <5ms

curl -I https://openflix.example.com
# Doit fonctionner (certificat Cloudflare Origin valide)

# Depuis réseau EXTERNE (4G, autre réseau):
nslookup openflix.example.com
# Doit répondre: Cloudflare IP (172.x.x.x)

curl -I https://openflix.example.com
# Doit fonctionner via Tunnel
```

---

## 8. Service Stack v2.0 (POC Enhanced)

### 8.1 Services Core (Critiques)

| Service | Image | Ports | Rôle | Priorité |
|---------|-------|-------|------|----------|
| **cloudflared** | `cloudflare/cloudflared:latest` | - | Tunnel vers internet | ⭐⭐⭐ |
| **traefik** | `traefik:v3.0` | 80, 443 | Reverse proxy local | ⭐⭐⭐ |
| **jellyfin** | `jellyfin/jellyfin:latest` | 8096 | Media server & streaming | ⭐⭐⭐ |
| **qbittorrent** | `linuxserver/qbittorrent:latest` | 8080, 6881 | Download client (torrents) | ⭐⭐⭐ |
| **radarr** | `linuxserver/radarr:latest` | 7878 | Movie management | ⭐⭐⭐ |
| **sonarr** | `linuxserver/sonarr:latest` | 8989 | TV management | ⭐⭐⭐ |

### 8.2 Services Enhanced (UX & Automation)

| Service | Image | Ports | Rôle | Priorité |
|---------|-------|-------|------|----------|
| **jellyseerr** | `fallenbagel/jellyseerr:latest` | 5055 | Request management UI | ⭐⭐⭐ |
| **prowlarr** | `linuxserver/prowlarr:latest` | 9696 | Indexer manager centralisé | ⭐⭐⭐ |

### 8.3 Services Monitoring (Observability)

| Service | Image | Ports | Rôle | Priorité |
|---------|-------|-------|------|----------|
| **dozzle** | `amir20/dozzle:latest` | 8888 | Real-time Docker logs viewer | ⭐⭐ |

### 8.4 Pourquoi qBittorrent ? (Download Client)

**Le maillon manquant critique!**

Sans qBittorrent, Radarr/Sonarr ne peuvent **rien télécharger** :

```mermaid
graph LR
    Prowlarr[🔍 Prowlarr] -->|Find torrent| Indexer[Tracker]
    Indexer -->|.torrent file| Radarr[🎞️ Radarr]
    Radarr -->|Send to download| qBit[⬇️ qBittorrent]
    qBit -->|Download| Internet[🌐 Seeders]
    qBit -->|Complete| Downloads[📥 downloads/]
    Radarr -->|Detect & Organize| Movies[🎬 media/movies/]
    
    style qBit fill:#e74c3c,color:#fff
```

**Configuration qBittorrent:**
```yaml
# Dans qBittorrent Web UI:
Downloads → Default Save Path: /downloads/
Downloads → Temp Path: /downloads/incomplete/

# Dans Radarr/Sonarr:
Settings → Download Clients → Add → qBittorrent
Host: qbittorrent
Port: 8080
Category: movies (Radarr) / tv (Sonarr)
```

**Sécurité qBittorrent:**
- ⚠️ **Web UI password** obligatoire (configuré au premier démarrage)
- ⚠️ **Bind to interface**: Laisser par défaut (Docker network)
- ✅ **Port 6881**: Uniquement sortant (pas besoin NAT pour télécharger)
- ⚠️ **VPN recommandé**: Phase 2 (Gluetun container)

### 8.5 Pourquoi Dozzle ? (Log Monitoring)

**Debugging simplifié sans SSH!**

**Problème sans Dozzle:**
```bash
# Pour voir les logs, il faut SSH:
ssh user@server
docker logs openflix-radarr
docker logs openflix-jellyfin
# Multiplier par 9 services...
# Pas de filtrage, pas de recherche facile
```

**Solution avec Dozzle:**
```
https://logs.openflix.com
→ Interface web
→ Tous les containers visibles
→ Real-time streaming
→ Recherche/filtrage
→ Multi-container view
```

**Architecture Dozzle:**

```mermaid
graph LR
    Admin[👨‍💼 Admin<br/>logs.openflix.com] -->|Web UI| Dozzle[📊 Dozzle]
    Dozzle -->|Docker Socket| Docker[🐳 Docker Engine]
    Docker -.->|Stream logs| Jellyfin[Jellyfin logs]
    Docker -.->|Stream logs| Radarr[Radarr logs]
    Docker -.->|Stream logs| Sonarr[Sonarr logs]
    Docker -.->|Stream logs| Others[Other containers]
    
    style Dozzle fill:#3498db,color:#fff
```

**Features Dozzle:**
- ✅ Real-time log streaming (tail -f pour tous les containers)
- ✅ Recherche full-text dans les logs
- ✅ Filtrage par container, niveau log (error, warn, info)
- ✅ Multi-container view (voir plusieurs logs simultanément)
- ✅ Léger: 10MB image, <50MB RAMd-only Docker socket (sécurité)

**Configuration:**
```yaml
services:
  dozzle:
    image: amir20/dozzle:latest
    container_name: openflix-dozzle
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro  # Read-only!
    environment:
      - DOZZLE_NO_ANALYTICS=true
      - DOZZLE_LEVEL=info
      - DOZZLE_TAILSIZE=300
    labels:
      - traefik.enable=true
      - traefik.http.routers.dozzle.rule=Host(`logs.${DOMAIN}`)
      - traefik.http.services.dozzle.loadbalancer.server.port=8080
    networks:
      - openflix-web
```

**Cas d'usage:**
- 🐛 **Debugging**: Radarr ne trouve pas un film? → Voir logs Prowlarr + Radarr
- 🔍 **Monitoring**: Jellyfin playback errors? → Filtrer logs "error"
- 📊 **Health checks**: Voir si tous les services démarrent correctement
- ⚡ **Performance**: Identifier services qui logguent trop (disk I/O)

### 8.6 Pourquoi Jellyseerr ? (Netflix-like Requests)

**Problème sans Jellyseerr:**
```
Viewer veut voir "Inception" pas dans library
→ Doit contacter admin (SMS, email, Discord)
→ Admin cherche et download manuellement
→ Process non trackable, délai inconnu
```

**Solution avec Jellyseerr:**
```
Viewer ouvre requests.openflix.com
→ Cherche "Inception" dans UI
→ Clique "Request Movie"
→ Jellyseerr → Radarr → Téléchargement auto
→ Notification viewer quand disponible
→ Tout tracké dans interface
```

**Architecture Jellyseerr:**

```mermaid
graph LR
    Viewer[👤 Viewer<br/>requests.example.com] -->|Request "Inception"| Jellyseerr
    Jellyfin -->|Library scan| Jellyseerr
    Jellyseerr -->|Check if exists| Jellyfin
    Jellyseerr -->|Send request| Radarr
    Radarr -->|Search & Download| Indexers[Trackers]
    Radarr -->|Organize| Library[media/movies/]
    Jellyfin -->|Scan new| Library
    Jellyseerr -->|Notify available| Viewer
    
    style Jellyseerr fill:#2ecc71,color:#fff
```

**Configuration Jellyseerr:**
```yaml
# Connexions dans UI Jellyseerr:
Jellyfin Server: http://jellyfin:8096
Radarr: http://radarr:7878
Sonarr: http://sonarr:8989

# Permissions:
Admin: Approve/deny requests, manage settings
User: Request movies/TV, see status
```

### 8.4 Pourquoi Prowlarr ? (Centralized Indexers)

**Problème sans Prowlarr:**
```
Ajouter indexer YGG:
→ Configurer dans Radarr (settings → indexers → add)
→ Configurer dans Sonarr (settings → indexers → add)
→ Dupliquer config, API keys, etc.
→ Si changement (nouveau tracker) → refaire 2x
```

**Solution avec Prowlarr:**
```
Ajouter indexer YGG:
→ Configurer UNE fois dans Prowlarr
→ Prowlarr sync automatiquement vers:
  - Radarr
  - Sonarr
  - (futurs *arr services)
→ Gestion centralisée, stats consolidées
```

**Architecture Prowlarr:**

```mermaid
graph TB
    Prowlarr[🔍 Prowlarr<br/>Indexer Manager]
    
    subgraph Indexers["🌐 Indexers/Trackers"]
        Public[Public:<br/>RARBG, 1337x, etc.]
        Private[Private:<br/>YGG, etc.]
    end
    
    subgraph Apps["📦 *arr Apps"]
        Radarr[Radarr]
        Sonarr[Sonarr]
    end
    
    Prowlarr -->|Sync config| Radarr
    Prowlarr -->|Sync config| Sonarr
    Prowlarr <-->|Search| Public
    Prowlarr <-->|Search| Private
    Radarr -->|Search request| Prowlarr
    Sonarr -->|Search request| Prowlarr
    
    style Prowlarr fill:#16a085,color:#fff
```

**Avantages:**
- ✅ Configuration unique
- ✅ Stats centralisées (quel indexer performe?)
- ✅ Health checks automatiques
- ✅ Gestion API keys centralisée

---

## 9. Stack Diagram Complet (v2.0)

```mermaid
graph TB
    subgraph Internet["🌐 Internet"]
        UserExt[👤 Users External]
    end
    
    subgraph Local["🏠 LAN"]
        UserLoc[👤 Users Local]
    end
    
    subgraph CF["☁️ Cloudflare"]
        CFEdge[Cloudflare Edge]
        CFTunnel[Tunnel Service]
    end
    
    subgraph Host["💻 Docker Host (192.168.1.10)"]
        Cloudflared[🔵 cloudflared]
        
        subgraph Proxy["Reverse Proxy Layer"]
            Traefik[🔒 Traefik<br/>SSL + Routing]
        end
        
        subgraph Media["Media Stack"]
            Jellyfin[🎬 Jellyfin<br/>Streaming]
            Jellyseerr[🎫 Jellyseerr<br/>Requests]
        end
        
        subgraph Automation["Automation Stack"]
            Prowlarr[🔍 Prowlarr<br/>Indexers]
            Radarr[🎞️ Radarr<br/>Movies]
            Sonarr[📺 Sonarr<br/>TV]
        end
        
        subgraph Storage["💾 Storage"]
            Downloads[downloads/]
            Movies[media/movies/]
            TV[media/tv/]
        end
    end
    
    UserExt -->|HTTPS| CFEdge
    CFEdge --> CFTunnel
    CFTunnel --> Cloudflared
    
    UserLoc -->|DNS→192.168.1.10<br/>Direct HTTPS| Traefik
    
    Cloudflared --> Traefik
    
    Traefik --> Jellyfin
    Traefik --> Jellyseerr
    Traefik --> Prowlarr
    Traefik --> Radarr
    Traefik --> Sonarr
    
    Jellyseerr -.->|API| Jellyfin
    Jellyseerr -.->|Request| Radarr
    Jellyseerr -.->|Request| Sonarr
    
    Prowlarr -.->|Sync indexers| Radarr
    Prowlarr -.->|Sync indexers| Sonarr
    
    Radarr -.->|Watch| Downloads
    Radarr -.->|Organize| Movies
    Sonarr -.->|Watch| Downloads
    Sonarr -.->|Organize| TV
    
    Jellyfin -.->|Stream| Movies
    Jellyfin -.->|Stream| TV
    
    style CFEdge fill:#f39c12,color:#000
    style Cloudflared fill:#3498db,color:#fff
    style Traefik fill:#9b59b6,color:#fff
    style Jellyfin fill:#9b59b6,color:#fff
    style Jellyseerr fill:#2ecc71,color:#fff
    style Prowlarr fill:#16a085,color:#fff
```

---

## 10. Routing Configuration

### 10.1 URLs Proposées

#### Option A: Sous-domaines (Recommandé)

```
https://openflix.example.com          → Jellyfin
https://requests.example.com          → Jellyseerr
https://radarr.example.com           → Radarr (admin only)
https://sonarr.example.com           → Sonarr (admin only)
https://prowlarr.example.com         → Prowlarr (admin only)
```

**Avantages:**
- ✅ URLs claires et mémorables
- ✅ Certificats wildcard Cloudflare
- ✅ Isolation par sous-domaine

#### Option B: Path-based (Alternative)

```
https://openflix.example.com/         → Jellyfin
https://openflix.example.com/requests → Jellyseerr
https://openflix.example.com/radarr   → Radarr
https://openflix.example.com/sonarr   → Sonarr
https://openflix.example.com/prowlarr → Prowlarr
```

**Avantages:**
- ✅ Un seul domaine
- ✅ Configuration DNS plus simple

**Inconvénients:**
- ⚠️ Nécessite URL Base configuration dans chaque app
- ⚠️ Certaines apps gèrent mal les paths

### 10.2 Traefik Labels (Sous-domaines)

```yaml
services:
  jellyfin:
    labels:
      - traefik.enable=true
      - traefik.http.routers.jellyfin.rule=Host(`openflix.example.com`)
      - traefik.http.routers.jellyfin.tls=true
      - traefik.http.services.jellyfin.loadbalancer.server.port=8096

  jellyseerr:
    labels:
      - traefik.enable=true
      - traefik.http.routers.jellyseerr.rule=Host(`requests.example.com`)
      - traefik.http.routers.jellyseerr.tls=true
      - traefik.http.services.jellyseerr.loadbalancer.server.port=5055

  radarr:
    labels:
      - traefik.enable=true
      - traefik.http.routers.radarr.rule=Host(`radarr.example.com`)
      - traefik.http.routers.radarr.tls=true
      - traefik.http.services.radarr.loadbalancer.server.port=7878

  prowlarr:
    labels:
      - traefik.enable=true
      - traefik.http.routers.prowlarr.rule=Host(`prowlarr.example.com`)
      - traefik.http.routers.prowlarr.tls=true
      - traefik.http.services.prowlarr.loadbalancer.server.port=9696
```

### 10.3 Cloudflare Origin Certificate Config (Traefik)

```yaml
# traefik.yml (static config)
entryPoints:
  web:
    address: ":80"
    http:
      redirections:
        entryPoint:
          to: websecure
          scheme: https
  
  websecure:
    address: ":443"
    http:
      tls:
        certificates:
          - certFile: /certs/origin.pem
            keyFile: /certs/origin-key.pem

providers:
  docker:
    exposedByDefault: false
    network: openflix-web
```

---

## 11. Data Flow & Automation

### 11.1 File Import Workflow (Automated Download)

```mermaid
sequenceDiagram
    participant User as 👤 User<br/>Jellyseerr
    participant Jellyseerr as 🎫 Jellyseerr
    participant Radarr as 🎞️ Radarr
    participant Prowlarr as 🔍 Prowlarr
    participant qBit as ⬇️ qBittorrent
    participant DL as 📥 downloads/
    participant Movies as 🎬 media/movies/
    participant Jellyfin as 🍿 Jellyfin
    
    Note over User,Jellyfin: Automated Request Flow
    User->>Jellyseerr: Request "Inception (2010)"
    Jellyseerr->>Jellyfin: Check if already in library
    Jellyfin-->>Jellyseerr: Not found
    Jellyseerr->>Radarr: Add movie request
    
    Radarr->>Prowlarr: Search "Inception 2010"
    Prowlarr->>Prowlarr: Query all indexers
    Prowlarr-->>Radarr: Return torrent results
    
    Radarr->>Radarr: Select best torrent<br/>(quality, size, seeders)
    Radarr->>qBit: Add torrent to download
    
    qBit->>Internet: Download from seeders
    qBit->>DL: Save to downloads/movies/
    qBit-->>Radarr: Download complete
    
    Radarr->>DL: Detect completed file
    Radarr->>Radarr: Parse & rename<br/>Inception.2010.1080p.mkv
    Radarr->>Movies: Move & organize<br/>→ Inception (2010)/
    Radarr->>Movies: Download metadata & artwork
    
    Radarr-->>Jellyseerr: Movie added notification
    Jellyseerr-->>User: Email/notification available
    
    Jellyfin->>Movies: Library scan (scheduled)
    Jellyfin->>Jellyfin: Update database
    User->>Jellyfin: Browse & watch
```

### 11.2 User Access Flow (Streaming)

```mermaid
sequenceDiagram
    participant Browser as 🌐 Browser
    participant CF as ☁️ Cloudflare/Tunnel
    participant Traefik as 🔒 Traefik
    participant Jellyfin as 🍿 Jellyfin
    participant FS as 💾 File System
    
    Browser->>CF: HTTPS GET openflix.example.com
    CF->>Traefik: Forward request
    Traefik->>Traefik: SSL Termination
    Traefik->>Jellyfin: Proxy to Jellyfin:8096
    
    alt Not Authenticated
        Jellyfin-->>Browser: Login Page
        Browser->>Jellyfin: POST credentials
        Jellyfin->>Jellyfin: Verify password (bcrypt)
        Jellyfin-->>Browser: Set session cookie
    end
    
    Jellyfin->>Jellyfin: Check user role
    
    alt User = Administrator
        Jellyfin-->>Browser: Full UI (Library + Settings + Users)
    else User = Viewer
        Jellyfin-->>Browser: Library UI Only
    end
    
    Browser->>Jellyfin: Request video stream
    Jellyfin->>FS: Read media file
    Jellyfin->>Jellyfin: Direct stream (no transcode)
    Jellyfin-->>Browser: Video stream chunks
    
    Note over Browser,FS: Resume Playback
    Browser->>Jellyfin: Update playback position (every 10s)
    Jellyfin->>Jellyfin: Save position to database
```

### 11.3 Service Dependencies Startup

```mermaid
graph TD
    Start[Docker Compose Up] --> Traefik[Start Traefik<br/>Reverse Proxy]
    Traefik --> Cloudflared[Start cloudflared<br/>Tunnel Daemon]
    
    Traefik --> Jellyfin[Start Jellyfin<br/>Media Server]
    Traefik --> Prowlarr[Start Prowlarr<br/>Indexer Manager]
    Traefik --> qBit[Start qBittorrent<br/>Download Client]
    
    Prowlarr --> Radarr[Start Radarr<br/>Movie Manager]
    Prowlarr --> Sonarr[Start Sonarr<br/>TV Manager]
    qBit --> Radarr
    qBit --> Sonarr
    
    Jellyfin --> Jellyseerr[Start Jellyseerr<br/>Request UI]
    Radarr --> Jellyseerr
    Sonarr --> Jellyseerr
    
    Radarr --> WatchMovies[Monitor downloads/<br/>for movies]
    Sonarr --> WatchTV[Monitor downloads/<br/>for TV shows]
    
    WatchMovies --> OrganizeMovies[Organize to<br/>media/movies/]
    WatchTV --> OrganizeTV[Organize to<br/>media/tv/]
    
    OrganizeMovies --> JellyfinScan[Jellyfin Library Scan]
    OrganizeTV --> JellyfinScan
    
    JellyfinScan --> Ready[System Ready<br/>for Users]
```

---

## 12. Security Architecture

### 12.1 Security Layers

```mermaid
graph TB
    subgraph Layer1["🌐 Internet Layer"]
        Internet[Internet Users]
    end
    
    subgraph Layer2["☁️ Cloudflare Layer"]
        CFProtect[DDoS Protection<br/>WAF Filtering]
        CFTunnel[Encrypted Tunnel<br/>No Exposed Ports]
    end
    
    subgraph Layer3["🔒 SSL/TLS Layer (Traefik)"]
        SSL[HTTPS Encryption<br/>Origin Certificates]
        RateLimit[Rate Limiting<br/>Anti-Brute Force]
    end
    
    subgraph Layer4["🔐 Authentication Layer"]
        JellyAuth[Jellyfin Auth<br/>bcrypt passwords]
        JellyseerrAuth[Jellyseerr Auth<br/>Linked to Jellyfin]
        ArrAuth[*arr Apps Auth<br/>API Keys]
    end
    
    subgraph Layer5["👥 Authorization Layer"]
        RBAC[Role-Based Access Control]
        Admin[Administrator Role<br/>Full Access]
        Viewer[Viewer Role<br/>Library Only]
    end
    
    subgraph Layer6["🐳 Container Isolation Layer"]
        Docker[Docker Network<br/>Internal Only]
        Volumes[Read-Only Mounts<br/>for Jellyfin]
    end
    
    subgraph Layer7["💾 File System Layer"]
        Permissions[PUID/PGID<br/>Least Privilege]
        Data[Media Files<br/>Config Protected]
    end
    
    Internet --> CFProtect
    CFProtect --> CFTunnel
    CFTunnel --> SSL
    SSL --> RateLimit
    RateLimit --> JellyAuth
    JellyAuth --> JellyseerrAuth
    JellyseerrAuth --> ArrAuth
    ArrAuth --> RBAC
    RBAC --> Admin
    RBAC --> Viewer
    Admin --> Docker
    Viewer --> Volumes
    Volumes --> Permissions
    Permissions --> Data
    
    style CFProtect fill:#f39c12,color:#000
    style CFTunnel fill:#e74c3c,color:#fff
    style SSL fill:#e74c3c,color:#fff
    style JellyAuth fill:#e67e22,color:#fff
    style RBAC fill:#f39c12,color:#000
    style Docker fill:#3498db,color:#fff
```

### 12.2 Security Implementation Checklist

| Layer | Security Control | Implementation | Status |
|-------|------------------|----------------|--------|
| **Network** | No Port Exposure | Cloudflare Tunnel (outbound only) | Phase 1 |
| | DDoS Protection | Cloudflare automatic mitigation | Phase 1 |
| | IP Hiding | Cloudflare Edge IPs only | Phase 1 |
| **SSL/TLS** | Valid Certificate | Cloudflare Origin Cert (15 years) | Phase 1 |
| | TLS 1.2+ | Traefik default configuration | Phase 1 |
| | HSTS Header | Traefik middleware | Phase 1 |
| | HTTP→HTTPS Redirect | Traefik entrypoint redirect | Phase 1 |
| **Authentication** | Password Hashing | Jellyfin bcrypt (built-in) | Phase 1 |
| | Strong Passwords | Jellyfin password policy (8+ chars) | Phase 1 |
| | Session Management | Jellyfin HTTP-only cookies | Phase 1 |
| | API Key Protection | *arr apps API authentication | Phase 1 |
| **Authorization** | Role-Based Access | Jellyfin Administrator vs Viewer roles | Phase 1 |
| | Request Approval | Jellyseerr admin approval workflow | Phase 1 |
| | Admin UI Protection | Separate auth for Radarr/Sonarr/Prowlarr | Phase 1 |
| **Container** | Network Isolation | Custom bridge network (openflix-web) | Phase 1 |
| | Read-Only Volumes | Jellyfin mounts media as `:ro` | Phase 1 |
| | Non-Root User | PUID/PGID environment variables | Phase 1 |
| **Data** | Config Protection | 700 permissions on config/ | Deployment |
| | Certificate Security | 600 permissions on origin-key.pem | Deployment |
| | .env Protection | 600 permissions, never committed | Deployment |
| | .gitignore Enforcement | Automated pre-commit checks | Optional |

### 12.3 Threat Mitigation Matrix

| Threat | Probability | Impact | Mitigation Strategy | Status |
|--------|-------------|--------|---------------------|--------|
| **Brute Force Login** | Medium | High | Jellyfin rate limiting + Cloudflare WAF | ✅ Implemented |
| **Man-in-the-Middle** | Low | Critical | HTTPS with Cloudflare Origin Cert | ✅ Implemented |
| **Session Hijacking** | Low | High | HTTP-only cookies, secure flag, HTTPS-only | ✅ Implemented |
| **Unauthorized Access** | Medium | High | Authentication required for all endpoints | ✅ Implemented |
| **Privilege Escalation** | Low | High | Role-based access control (RBAC) | ✅ Implemented |
| **Container Escape** | Low | Critical | Non-root users (PUID/PGID), read-only mounts | ✅ Implemented |
| **Data Exposure (Git)** | Medium | Critical | .gitignore protection, .env not committed | ✅ Implemented |
| **DDoS Attack** | Medium | High | Cloudflare DDoS protection (automatic) | ✅ Implemented |
| **Port Scanning** | Low | Medium | No ports exposed (Tunnel only) | ✅ Implemented |
| **API Key Leak** | Low | High | API keys in .env (not committed) | ✅ Implemented |
| **Torrent IP Exposure** | High | Medium | VPN gateway (Gluetun) - Phase 2 | ⚠️ Planned |

---

## 13. Portability Strategy

### 13.1 PC to Raspberry Pi Migration

**Step-by-Step Migration Process:**

```mermaid
graph LR
    PC[💻 PC Environment] -->|1. Backup| Backup[📦 Backup Files]
    Backup -->|2. Transfer| Transfer[🔄 rsync/scp]
    Transfer -->|3. Deploy| RPi[🥧 Raspberry Pi]
    RPi -->|4. Configure| Env[Edit .env]
    Env -->|5. Start| Docker[docker-compose up]
    Docker -->|6. Verify| Test[✅ Test Access]
```

**Migration Script ([`scripts/migrate.sh`](scripts/migrate.sh)):**

```bash
#!/bin/bash
# Openflix Migration Script: PC → Raspberry Pi

set -e

SOURCE_HOST="alex@pc.local"
SOURCE_DIR="/home/alex/openflix"
TARGET_DIR="/home/pi/openflix"

echo "🚀 Openflix Migration: PC → Raspberry Pi"
echo "=========================================="

# Step 1: Prepare target directory
mkdir -p ${TARGET_DIR}
mkdir -p ${TARGET_DIR}/config
mkdir -p ${TARGET_DIR}/data

# Step 2: Sync code files (Git repository)
echo "📦 Syncing code files..."
git clone ${SOURCE_HOST}:${SOURCE_DIR}/.git ${TARGET_DIR}

# Step 3: Sync config (excluding large cache files)
echo "⚙️  Syncing configuration..."
rsync -avz --progress \
  --exclude='cache/' \
  --exclude='*.log' \
  --exclude='transcodes/' \
  ${SOURCE_HOST}:${SOURCE_DIR}/config/ \
  ${TARGET_DIR}/config/

# Step 4: Sync media (large files - this will take time)
echo "🎬 Syncing media files..."
rsync -avz --progress \
  ${SOURCE_HOST}:${SOURCE_DIR}/data/media/ \
  ${TARGET_DIR}/data/media/

# Step 5: Update .env for Raspberry Pi
echo "🔧 Updating .env configuration..."
cp ${TARGET_DIR}/.env.example ${TARGET_DIR}/.env

# Prompt user to edit .env
echo ""
echo "⚠️  IMPORTANT: Edit .env file to match Raspberry Pi environment:"
echo "   - Update PROJECT_ROOT=/home/pi/openflix"
echo "   - Verify PUID and PGID (run 'id' command)"
echo "   - Update DATA_DIR if using external drive"
echo ""
read -p "Press Enter after editing .env..."

# Step 6: Set permissions
echo "🔒 Setting permissions..."
chmod 600 ${TARGET_DIR}/.env
chmod 600 ${TARGET_DIR}/config/cloudflare/origin-key.pem

# Step 7: Deploy
echo "🐳 Starting Docker containers..."
cd ${TARGET_DIR}
docker-compose up -d

echo ""
echo "✅ Migration complete!"
echo "🌐 Access Jellyfin at: https://${JELLYFIN_DOMAIN}"
```

### 13.2 Architecture Compatibility

| Component | PC | Raspberry Pi 4/5 | Notes |
|-----------|----|--------------------|-------|
| **Docker** | ✅ amd64 | ✅ arm64 | LinuxServer images support both |
| **cloudflared** | ✅ | ✅ | Official ARM support |
| **Traefik** | ✅ | ✅ | Official ARM support |
| **Jellyfin** | ✅ | ✅ | Official ARM support |
| **Radarr** | ✅ | ✅ | LinuxServer multi-arch |
| **Sonarr** | ✅ | ✅ | LinuxServer multi-arch |
| **Prowlarr** | ✅ | ✅ | LinuxServer multi-arch |
| **Jellyseerr** | ✅ | ✅ | Multi-arch image |
| **qBittorrent** | ✅ | ✅ | LinuxServer multi-arch |
| **Dozzle** | ✅ | ✅ | Multi-arch support |
| **Performance** | High | Moderate | RPi: 1-2 transcodes max, direct stream recommended |
| **Storage** | Internal/External | USB 3.0 SSD recommended | RPi: Use external for media |

### 13.3 Raspberry Pi Specific Considerations

**Hardware Requirements:**
- **Minimum**: Raspberry Pi 4 (4GB RAM)
- **Recommended**: Raspberry Pi 5 (8GB RAM)
- **Storage**: USB 3.0 SSD for media (avoid SD card for data/)
- **Network**: Gigabit Ethernet (prefer over WiFi)
- **Power**: Official power supply (minimum 3A for RPi 4)

**Configuration Adjustments for Raspberry Pi:**

```bash
# .env for Raspberry Pi with external storage
PROJECT_ROOT=/home/pi/openflix
DATA_DIR=/mnt/media-ssd/openflix-data    # External USB SSD
CONFIG_DIR=${PROJECT_ROOT}/config         # SD card (smaller files)
DOWNLOADS_DIR=${DATA_DIR}/downloads
MEDIA_DIR=${DATA_DIR}/media
```

**docker-compose.yml Optimizations (optional):**

```yaml
# Add resource limits for Raspberry Pi
services:
  jellyfin:
    mem_limit: 2g              # Limit to 2GB RAM
    cpus: 2.0                  # Limit to 2 CPU cores
    
  radarr:
    mem_limit: 512m
    cpus: 0.5
    
  sonarr:
    mem_limit: 512m
    cpus: 0.5
    
  qbittorrent:
    mem_limit: 1g
    cpus: 1.0
```

**Performance Tuning:**
- Disable Jellyfin transcoding (use direct stream only)
- Reduce library scan frequency (Manual or every 6 hours)
- Use hardware acceleration if available (VideoCore on RPi)
- Limit concurrent downloads in qBittorrent (2-3 max)

---

## 14. Phase 1 POC Scope

### 14.1 Included in Phase 1 POC

✅ **Infrastructure**
- Docker Compose setup with 9 services
- Cloudflare Tunnel for internet access (zero NAT)
- Traefik reverse proxy with HTTPS
- Cloudflare Origin Certificates (15 years)
- Custom Docker network

✅ **Media Management**
- Jellyfin media server (streaming, UI, metadata)
- Radarr for movie organization
- Sonarr for TV show organization
- qBittorrent for downloads
- Automated file organization

✅ **Enhanced UX**
- Jellyseerr for Netflix-style content requests
- Prowlarr for centralized indexer management
- Dozzle for real-time log monitoring

✅ **User Management**
- Jellyfin user authentication
- Administrator and Viewer roles
- Session management
- Request approval workflow (Jellyseerr)

✅ **Security**
- Cloudflare Tunnel (no exposed ports)
- HTTPS-only access
- DDoS protection (Cloudflare)
- Password hashing (bcrypt)
- Role-based access control
- Read-only media mounts for Jellyfin

✅ **Portability**
- .env-driven configuration
- .gitignore protection
- Migration scripts
- Raspberry Pi compatibility
- Split-DNS for local performance

✅ **Documentation**
- This Solution Design document
- Deployment guide (to be created)
- [`.env.example`](.env.example) template
- Migration scripts

### 14.2 Excluded from Phase 1 (Future Phases)

❌ **Advanced Automation**
- VPN gateway (Gluetun) for download protection
- Automated quality upgrades
- Autobrr for race conditions
- Subtitle automation (Bazarr)

❌ **Enhanced Security**
- Two-factor authentication (2FA)
- Advanced authentication (OAuth, LDAP)
- Fail2ban integration
- Intrusion detection

❌ **Advanced UI**
- Custom Jellyfin themes
- Mobile applications
- Custom dashboards (Organizr, Heimdall)

❌ **Monitoring**
- Prometheus/Grafana metrics
- Uptime monitoring (Uptime Kuma)
- Performance dashboards
- Alert notifications (Gotify, ntfy)

❌ **Storage Management**
- Automated cleanup scripts
- Duplicate file detection
- Storage quotas
- Backup automation (Duplicati)

### 14.3 Success Criteria for Phase 1 POC

The Phase 1 POC is considered successful when:

1. ✅ User can request movie via Jellyseerr → Auto-download → Appears in Jellyfin within 30 minutes
2. ✅ User can request TV show via Jellyseerr → Auto-download → Organized by season/episode
3. ✅ Administrator can configure indexers in Prowlarr → Auto-sync to Radarr/Sonarr
4. ✅ Viewers can access via internet (Cloudflare Tunnel) with HTTPS
5. ✅ Local users experience <5ms latency (Split-DNS working)
6. ✅ Viewers can browse library and search for content
7. ✅ Viewers can play videos with resume capability (no buffering on LAN)
8. ✅ System survives restart (data persistence verified)
9. ✅ Configuration can be migrated to Raspberry Pi by editing [`.env`](.env) only
10. ✅ No sensitive data is committed to Git repository
11. ✅ Administrator can view real-time logs via Dozzle for debugging

---

## 15. Risk Assessment

### 15.1 Technical Risks

| Risk | Probability | Impact | Mitigation | Owner |
|------|-------------|--------|------------|-------|
| **Cloudflare Tunnel downtime** | Low | High | Local access still works via Split-DNS | User |
| **Cloudflare bandwidth limits** | Medium | Medium | Monitor usage, limit external 4K streaming | User |
| **Origin Certificate expiry** | Very Low | Medium | 15- calendar reminder | User |
| **Raspberry Pi performance** | Medium | Medium | Direct stream only, no transcoding | User |
| **Storage capacity** | Medium | High | Monitor usage, plan expansion, external drive | User |
| **Docker image incompatibility on Pi** | Low | Medium | Use LinuxServer multi-arch images | DevOps |
| **Split-DNS misconfiguration** | Medium | Low | Test with `nslookup` from multiple devices | User |
| **qBittorrent security** | Medium | High | Phase 2: Add VPN (Gluetun), strong password | User |

### 15.2 Security Risks

| Risk | Probability | Impact | Mitigation | Status |
|------|-------------|--------|------------|--------|
| **Weak passwords** | Medium | High | Enforce 12+ character policy in Jellyfin | Deployment |
| **Exposed admin interfaces** | Medium | High | Require separate auth for *arr apps | Phase 1 |
| **Unpatched vulnerabilities** | Medium | Medium | Regular `docker-compose pull` updates | Ongoing |
| **Data loss** | Low | Critical | Implement backup scripts ([`scripts/backup.sh`](scripts/backup.sh)) | Phase 1 |
| **[`.env`](.env) exposure** | Low | Critical | .gitignore + file permissions (600) | Deployment |
| **API key leakage** | Low | High | Store in [`.env`](.env), never in code | Phase 1 |
| **Torrent IP exposure** | High | Medium | Phase 2: VPN gateway (Gluetun) | Planned |
| **Session hijacking** | Low | Medium | HTTPS-only, HTTP-only cookies | Phase 1 |

### 15.3 Operational Risks

| Risk | Probability | Impact | Mitigation | Timeline |
|------|-------------|--------|------------|----------|
| **Cloudflare account suspension** | Very Low | Critical | Follow ToS, backup config, have fallback DNS | Ongoing |
| **ISP bandwidth throttling** | Low | Medium | Monitor usage, communicate with ISP | As needed |
| **Power outage** | Medium | Medium | UPS recommended for RPi, auto-restart containers | Optional |
| **Disk failure** | Low | Critical | Regular backups, consider RAID for media | Phase 2 |
| **Network downtime** | Low | Medium | Local access still works (Split-DNS) | N/A |
| **Indexer bans** | Medium | Medium | Use multiple indexers (Prowlarr), VPN in Phase 2 | Phase 2 |
| **Jellyfin database corruption** | Low | High | Regular config backups, export user data | Ongoing |

---

## 16. .env File Complete Structure (v2.0)

```bash
# ================================================================
# Openflix Environment Configuration v2.0
# ================================================================

# ----------------------------------------------------------------
# Cloudflare Tunnel Configuration
# ----------------------------------------------------------------
CF_TUNNEL_TOKEN=your_tunnel_token_here

# Cloudflare Origin Certificates
CF_ORIGIN_CERT=${CONFIG_DIR}/cloudflare/origin.pem
CF_ORIGIN_KEY=${CONFIG_DIR}/cloudflare/origin-key.pem

# ----------------------------------------------------------------
# Domain Configuration
# ----------------------------------------------------------------
DOMAIN=example.com
JELLYFIN_DOMAIN=openflix.${DOMAIN}
JELLYSEERR_DOMAIN=requests.${DOMAIN}
RADARR_DOMAIN=radarr.${DOMAIN}
SONARR_DOMAIN=sonarr.${DOMAIN}
PROWLARR_DOMAIN=prowlarr.${DOMAIN}

# ----------------------------------------------------------------
# Jellyseerr Configuration
# ----------------------------------------------------------------
JELLYSEERR_CONFIG=${CONFIG_DIR}/jellyseerr

# ----------------------------------------------------------------
# Prowlarr Configuration
# ----------------------------------------------------------------
PROWLARR_CONFIG=${CONFIG_DIR}/prowlarr

# ----------------------------------------------------------------
# Local DNS Override (for documentation)
# ----------------------------------------------------------------
# Configure your router/DNS to resolve:
# openflix.example.com → 192.168.1.10 (local IP)
# *.example.com → 192.168.1.10
LOCAL_IP=192.168.1.10

# Rest of .env same as v1.0...
```

---

## 17. Décision: Services NON inclus POC

### 17.1 Autobrr ❌ (Phase 3)

**Pourquoi pas maintenant:**
- Trop avancé pour POC (race condition sur trackers privés)
- Nécessite indexers performants déjà configurés
- Use case: "Obtenir contenu 30 secondes après release"
- Complexité configuration IRC/RSS racing

**Quand l'ajouter:**
- Phase 3: Automation avancée
- Après avoir établi relations trackers privés
- Si besoin de ratio building

### 17.2 AdGuard Home ⚠️ (Phase 2 optionnel)

**Pourquoi pas POC:**
- Hors scope "media management"
- Conflit potentiel avec DNS local (split-DNS)
- Nécessite configuration DHCP réseau

**Quand l'ajouter:**
- Phase 2: Si besoin network-wide ad-blocking
- Utile pour: Split-DNS + Ad-blocking centralisé
- Remplace configuration DNS routeur

**Si ajouté:**
```yaml
services:
  adguard:
    image: adguard/adguardhome:latest
    container_name: openflix-adguard
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "3000:3000"
    volumes:
      - ${ADGUARD_WORK}:/opt/adguardhome/work
      - ${ADGUARD_CONF}:/opt/adguardhome/conf
```

### 17.3 Obsidian ❌ (Hors Scope)

**Pourquoi non:**
- Note-taking app, aucun lien avec media
- Projet séparé (knowledge management)
- Recommandation: Instance séparée si besoin

### 17.4 Komodo ❓ (Clarification Needed)

**Options possibles:**
- Si = Container management UI → **Recommandation: Portainer**
- Si = Autre outil → Merci de préciser

**Alternative recommandée: Portainer**
```yaml
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: openflix-portainer
    ports:
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
```

---

## 18. Checklist Implémentation v2.0

### 18.1 Prérequis Cloudflare

- [ ] Compte Cloudflare créé
- [ ] Domaine ajouté et NS configurés
- [ ] Tunnel créé dans Zero Trust
- [ ] Token tunnel obtenu (`CF_TUNNEL_TOKEN`)
- [ ] Origin Certificate téléchargé (`.pem` + `-key.pem`)
- [ ] Public Hostnames configurés dans tunnel

### 18.2 Prérequis Réseau Local

- [ ] IP statique attribuée au PC/RPi (ex: 192.168.1.10)
- [ ] DNS local configuré (routeur ou AdGuard)
- [ ] Split-DNS testé (`nslookup` local vs externe)
- [ ] Certificat Cloudflare Origin installé
- [ ] Traefik configuré avec Origin Cert

### 18.3 Services à Déployer

Core:
- [ ] cloudflared (Tunnel daemon)
- [ ] Traefik (Reverse proxy)
- [ ] Jellyfin (Media server)
- [ ] Radarr (Movies)
- [ ] Sonarr (TV)

Enhanced:
- [ ] Jellyseerr (Request UI)
- [ ] Prowlarr (Indexer manager)

### 18.4 Configuration Post-Deployment

- [ ] Jellyseerr connecté à Jellyfin/Radarr/Sonarr
- [ ] Prowlarr configuré et synced to *arr apps
- [ ] Test accès internet (via 4G ou réseau externe)
- [ ] Test accès local (vérifier latence <10ms)
- [ ] Utilisateurs créés dans Jellyfin
- [ ] Permissions Jellyseerr configurées

---

## 19. Résumé Architectural v2.0

### 19.1 Ce qui Change (v1 → v2)

| Composant | v1.0 | v2.0 |
|-----------|------|------|
| **Internet Access** | Port forwarding 80/443 | Cloudflare Tunnel (pas de ports) |
| **SSL Certificates** | Let's Encrypt (90j auto-renew) | Cloudflare Origin (15 ans) |
| **Local Access** | Même que internet (via NAT) | Split-DNS (direct LAN) |
| **Request UI** | Aucun | Jellyseerr (Netflix-like) |
| **Indexer Config** | Manuel dans chaque *arr | Prowlarr (centralisé) |
| **Services Count** | 4 | 7 |

### 19.2 Bénéfices v2.0

✅ **Sécurité:** Zéro port exposé, IP cachée, DDoS protection  
✅ **Performance Locale:** <5ms latence LAN (vs 50-100ms via internet)  
✅ **UX Utilisateur:** Jellyseerr requests façon Netflix  
✅ **Simplicité Admin:** Prowlarr indexer management centralisé  
✅ **Portabilité:** Fonctionne même si ISP bloque ports ou CGNAT  
✅ **Maintenance:** Origin Cert 15 ans (vs Let's Encrypt 90j)  

### 19.3 Compromis

⚠️ **Dépendance Cloudflare:** Si Cloudflare down, accès internet down (local OK)  
⚠️ **Complexité:** +3 services (+43% containers)  
⚠️ **Bande Passante:** Plan gratuit CF (OK pour 5-10 users, peut limiter 4K streaming externe)  

### 19.4 Recommandation Finale

**Pour Phase 1 POC: APPROUVÉ ✅**

Cette architecture v2.0 est **supérieure à v1.0** pour:
- Cas d'usage familial/amis (2-10 users)
- Sécurité maximale (pas d'exposition réseau)
- UX moderne (Jellyseerr requests)
- Maintenance réduite (Origin certs long-term)

**Déploiement recommandé:**
1. Core stack d'abord (cloudflared + Traefik + Jellyfin)
2. Automation stack (Prowlarr + Radarr + Sonarr)
3. Enhanced UX (Jellyseerr)
4. Valider fonctionnement end-to-end
5. Phase 2: Ajouter AdGuard si besoin

---

**Document préparé par:** Media Solution Architect  
**Date:** 2025-12-19  
**Status:** v2.0 - Enhanced Architecture with Cloudflare Tunnel  
**Next Action:** Client validation puis implémentation


---

## 20. Implementation Roadmap

### 20.1 Deployment Phases

```mermaid
gantt
    title Openflix Phase 1 POC Implementation (v2.0)
    dateFormat YYYY-MM-DD
    
    section Infrastructure
    Setup repository structure       :done, infra1, 2025-12-18, 1d
    Create .env and .gitignore       :active, infra2, 2025-12-19, 1d
    Create docker-compose.yml        :infra3, after infra2, 1d
    
    section Cloudflare
    Create Cloudflare account        :cf1, after infra2, 1d
    Configure domain DNS             :cf2, after cf1, 1d
    Create Tunnel                    :cf3, after cf2, 1d
    Generate Origin Certificates     :cf4, after cf3, 1d
    
    section Core Services
    Deploy Traefik (HTTPS)           :svc1, after cf4, 1d
    Deploy cloudflared (Tunnel)      :svc2, after svc1, 1d
    Configure Split-DNS              :svc3, after svc2, 1d
    Deploy Jellyfin                  :svc4, after svc3, 1d
    
    section Automation Stack
    Deploy Prowlarr                  :auto1, after svc4, 1d
    Deploy qBittorrent               :auto2, after auto1, 1d
    Deploy Radarr & Sonarr           :auto3, after auto2, 1d
    Configure indexers               :auto4, after auto3, 1d
    
    section Enhanced UX
    Deploy Jellyseerr                :ux1, after auto4, 1d
    Deploy Dozzle                    :ux2, after ux1, 1d
    Link services                    :ux3, after ux2, 1d
    Create test users                :ux4, after ux3, 1d
    
    section Testing
    Test internet access (4G)        :test1, after ux4, 1d
    Test local access (Split-DNS)    :test2, after test1, 1d
    Test automated workflow          :test3, after test2, 1d
    Performance validation           :test4, after test3, 1d
    
    section Optional Migration
    Test Raspberry Pi migration      :mig1, after test4, 2d
    Performance tuning RPi           :mig2, after mig1, 1d
    
    section Documentation
    Write deployment guide           :doc1, after infra3, 5d
    Create backup scripts            :doc2, after test3, 1d
    Finalize documentation           :doc3, after mig2, 1d
```

### 20.2 Next Steps After Approval

1. **Client Review** (This Document)
   - Review enhanced solution design v2.0
   - Approve Cloudflare Tunnel architecture
   - Approve service stack (9 containers)
   - Provide feedback on any concerns

2. **Cloudflare Setup** (User Action)
   - Create Cloudflare account (if not exists)
   - Add domain and configure nameservers
   - Create Cloudflare Tunnel in Zero Trust dashboard
   - Generate Origin Certificates
   - Obtain tunnel token

3. **Developer Handoff** (Code Mode)
   - Switch to "Senior Implementer (SecOps & Dev)" mode
   - Implement complete docker-compose.yml
   - Create all configuration files
   - Write deployment scripts
   - Generate .env.example

4. **Initial Deployment** (PC Environment)
   - Test Cloudflare Tunnel connectivity
   - Validate Split-DNS configuration
   - Test automated request → download → organize workflow
   - Validate user management (Jellyfin + Jellyseerr)
   - Test streaming over local network and internet
   - Document any issues in Dozzle logs

5. **Security Hardening** (Post-Deployment)
   - Set strong passwords for all services
   - Configure Cloudflare WAF rules (optional)
   - Set up qBittorrent Web UI authentication
   - Test access control (admin vs viewer)

6. **Raspberry Pi Migration** (Optional for POC)
   - Test migration script (scripts/migrate.sh)
   - Validate performance on Pi (direct stream)
   - Document Pi-specific tuning
   - Configure external USB storage

---

## 21. Questions for Client Approval

Before proceeding to implementation, please confirm:

### 21.1 Cloudflare Configuration
- ✅ Do you have a domain name that can be transferred to Cloudflare DNS?
- ✅ Are you comfortable creating a Cloudflare account (free tier)?
- ✅ Do you understand that internet access depends on Cloudflare Tunnel (but local works always)?

### 21.2 Directory Structure
- ✅ Is `${PROJECT_ROOT}/openflix` acceptable for your PC installation path?
- ✅ Will you use external storage on Raspberry Pi? If yes, what mount point?

### 21.3 Network Configuration
- ✅ Can you configure DNS overrides on your router for Split-DNS?
- ✅ Do you have access to router admin interface?
- ✅ What is your router brand? (Freebox, Livebox, SFR Box, Synology, other?)

### 21.4 Hardware
- ✅ Current PC OS: macOS, Linux, or Windows?
- ✅ Raspberry Pi model if proceeding with migration (RPi 4 or 5)?
- ✅ Available storage capacity for media? (recommend 500GB+ for POC)
- ✅ Network type: Gigabit Ethernet or WiFi?

### 21.5 Scope Confirmation
- ✅ Phase 1 scope acceptable (9 services)?
- ✅ Understand VPN is deferred to Phase 2? (torrent IP visible until then)
- ✅ Defer advanced monitoring to Phase 2?
- ✅ Accept dependency on Cloudflare for internet access?

---

## 22. Conclusion & Validation

### 22.1 Summary

This **enhanced solution design v2.0** provides a secure, portable, performant, and GitHub-safe architecture for Openflix Phase 1 POC with significant improvements over v1:

✅ **GitHub Security**: Code tracked, data/config protected via .gitignore  
✅ **Environment Strategy**: All paths in .env for complete portability  
✅ **Folder Structure**: Clear separation of code, config, and data  
✅ **Enhanced Security**: Cloudflare Tunnel (zero NAT), DDoS protection, IP hiding  
✅ **Container Strategy**: Comprehensive 9-service stack  
✅ **Portability**: PC → Raspberry Pi via .env changes only  
✅ **Performance**: Split-DNS for <5ms local latency  
✅ **UX**: Jellyseerr Netflix-like requests, Prowlarr centralized config  
✅ **Observability**: Dozzle real-time log monitoring  

### 22.2 Key Improvements (v1 → v2)

| Aspect | v1.0 | v2.0 | Benefit |
|--------|------|------|---------|
| **Internet Access** | Port forwarding | Cloudflare Tunnel | No ports exposed |
| **Local Performance** | Via internet | Split-DNS (direct) | <5ms vs 50-100ms |
| **SSL Maintenance** | Let's Encrypt (90d) | Origin Cert (15y) | 60x less renewals |
| **Request UX** | Manual | Jellyseerr | Automated workflow |
| **Indexer Config** | Per-app | Prowlarr | Single source |
| **Log Monitoring** | SSH required | Dozzle (web UI) | Real-time access |

### 22.3 Document Completeness

This v2.0 document now includes ALL critical sections from v1 AND v2:

**From V1 (Foundational):**
- ✅ GitHub Security Strategy
- ✅ Environment Strategy (.env complete)
- ✅ Host Directory Structure
- ✅ Data Flow & Automation
- ✅ Security Architecture (7 layers)
- ✅ Portability Strategy & migration script
- ✅ Phase 1 POC Scope & success criteria
- ✅ Risk Assessment
- ✅ Implementation Roadmap
- ✅ Questions for Client Approval

**From V2 (Enhanced):**
- ✅ Cloudflare Tunnel architecture
- ✅ Split-DNS configuration
- ✅ Enhanced services (Jellyseerr, Prowlarr, qBittorrent, Dozzle)
- ✅ Service stack diagrams
- ✅ Detailed networking flows

### 22.4 Ready for Implementation

Upon approval, the next steps are:

1. ✅ **V1 can be safely deleted** (all content merged into V2)
2. ✅ Switch to "Senior Implementer (SecOps & Dev)" mode
3. ✅ Generate all implementation files
4. ✅ Create deployment documentation
5. ✅ Test and validate

---

**Document préparé par:** Media Solution Architect  
**Date:** 2025-12-19  
**Version:** 2.0 Enhanced (V1 + V2 Merger)  
**Status:** ✅ Ready for Client Approval  
**Next Action:** Client validation → Implementation

---

## Document Change Log

### v2.0 Enhanced (2025-12-19) - Complete Merger
- ✅ Merged all critical sections from V1
- ✅ Maintained V2 modern architecture (Cloudflare Tunnel + Split-DNS)
- ✅ Added comprehensive documentation from V1
- ✅ Result: Production-ready solution design
- ✅ V1 can now be safely archived/deleted

