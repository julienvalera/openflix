# Openflix - AI Project Context

## Project Vision

Openflix is a private media management system designed to provide a high-quality, streaming-platform-like experience for watching a personal movie collection at home.

### Core Objectives
- **Private & Secure**: Full ownership and control of hardware and data
- **High-Quality Interface**: User experience comparable to major streaming platforms
- **Automated Organization**: Manual content acquisition with automatic library organization
- **Home-Focused**: Designed for personal/family use on local network

### Project Status
- **Phase**: Solution Architecture Completed
- **Current Mode**: Solution Architect - Ready for Implementation
- **Next Steps**: Implementation (Code/Senior Implementer mode)

### Architecture Approach (Phase 1 POC)
- **Content Acquisition**: Automated via Jellyseerr requests → Radarr/Sonarr → qBittorrent
- **Content Organization**: Automatic (downloads → organized library with metadata)
- **Metadata**: Automatic (TMDB/TVDB enrichment via *arr apps)
- **Access**: Cloudflare Tunnel (zero NAT) + Split-DNS for local performance
- **Security**: No exposed ports, DDoS protection, HTTPS with Origin Certificates (15 years)
- **Users**: Administrator (1) + Viewers (family/friends, 2-10 users)
- **UX**: Netflix-like request interface (Jellyseerr), real-time log monitoring (Dozzle)
- **Scale**: Production-ready for 500GB+ media library
- **Portability**: PC → Raspberry Pi migration via .env changes only

### Key Features (Phase 1 POC)
- **9-Service Stack**: cloudflared, Traefik, Jellyfin, Jellyseerr, Prowlarr, Radarr, Sonarr, qBittorrent, Dozzle
- **User Authentication**: Jellyfin (bcrypt) + Role-based access (Admin/Viewer)
- **HTTPS/SSL**: Cloudflare Origin Certificates (no Let's Encrypt renewal hassle)
- **Internet Access**: Cloudflare Tunnel (no port forwarding, works with CGNAT)
- **Local Access**: Split-DNS for direct LAN access (<5ms latency)
- **Automated Workflow**: User requests → Auto-download → Auto-organize → Notify
- **Centralized Indexers**: Prowlarr manages all trackers (sync to Radarr/Sonarr)
- **Observability**: Dozzle for real-time Docker logs via web UI

## Key Principles
1. User experience comes first
2. Privacy and data ownership are non-negotiable
3. Automation should reduce friction, not create complexity
4. The system should feel like a premium product

## Documentation Structure
- [`AI_README.md`](AI_README.md) - This file, context for AI assistant
- [`docs/FUNCTIONAL_SPEC.md`](docs/FUNCTIONAL_SPEC.md) - Functional requirements and user stories (completed)
- [`docs/SOLUTION_DESIGN.md`](docs/SOLUTION_DESIGN.md) - Complete solution architecture (Phase 1 POC ready)
- [`docker-compose.yml`](docker-compose.yml) - Container orchestration (to be generated)
- [`.env.example`](.env.example) - Environment template (to be generated)
- [`scripts/`](scripts/) - Automation scripts (to be created: setup.sh, backup.sh, migrate.sh)

## Architecture Highlights
- **Zero Port Exposure**: Cloudflare Tunnel eliminates NAT/port forwarding
- **Performance**: Split-DNS ensures <5ms local latency (vs 50-100ms via internet)
- **GitHub Security**: Clear separation between code (tracked) and data/config (ignored)
- **Portability**: .env-driven configuration enables PC → Raspberry Pi migration
- **9-Service Stack**: Comprehensive media automation with Netflix-like UX

---
*Last Updated: 2025-12-19*

