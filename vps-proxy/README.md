# Proxy SOCKS5 pour SearXNG (via Tailscale)

Ce dossier est à copier sur ton autre VPS pour que les requêtes sortantes de SearXNG puissent passer par son IP publique via Tailscale.

## Déploiement sur l'autre VPS

1. Récupère l'IP Tailscale du VPS :
   ```bash
   tailscale ip -4
   ```

2. Crée le fichier `.env` et renseigne cette IP :
   ```bash
   cp .env.example .env
   nano .env
   ```

3. Lance le conteneur :
   ```bash
   docker compose up -d
   # ou avec Podman :
   # podman-compose up -d
   ```

Le port `1080` est lié uniquement à `VPS_TAILSCALE_IP`, il n'est donc pas accessible depuis Internet.
