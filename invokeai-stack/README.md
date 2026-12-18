# InvokeAI Multi-Utilisateurs — Stack Docker Compose (Sujet E, 5A EPF)

Déploiement reproductible et sécurisé d'**InvokeAI v7.0.0** (mode multi-utilisateurs, file d'attente équitable Round Robin, libération automatique de la VRAM) derrière **Caddy** (TLS, en-têtes de sécurité, rate limiting par IP) avec supervision locale **Prometheus + DCGM Exporter + Node Exporter**, conçu pour la VM GPU partagée de l'école (`userE@10.3.52.69`, NVIDIA L40S 46 Go VRAM).

---

## 1. Architecture

```mermaid
flowchart LR
    Users["Utilisateurs / Enseignants<br/>(HTTPS :8443)"] --> Caddy["Caddy 2.11.9 (xcaddy)<br/>TLS + HSTS + Rate Limit par route<br/>Max Body 25 MB + WS/SSE"]
    Caddy -->|Réseau interne app| InvokeAI["InvokeAI v7.0.0-cuda<br/>multiuser: true | round_robin<br/>VRAM unload: 10 min<br/>(aucun port public)"]
    InvokeAI -->|CUDA| GPU["NVIDIA L40S<br/>46 Go VRAM"]
    InvokeAI -->|Volume persistant| NFS["/var/datalake/home/userE/invokeai<br/>(modèles .safetensors, SQLite, galeries)"]

    Admin["Admin via tunnel SSH<br/>127.0.0.1:9091"] --> Prom["Prometheus v3.17.0<br/>(rétention 15j, alertes)"]
    Prom -->|Réseau mon| DCGM["DCGM Exporter<br/>(VRAM, Temp, Util GPU)"]
    Prom -->|Réseau mon| Node["Node Exporter<br/>(CPU, RAM, Disque NFS)"]
```

### Choix techniques clés (vérifiés sur la VM cible)
- **Versions épinglées** (jamais `:latest`) dans `.env` :
  - `ghcr.io/invoke-ai/invokeai:v7.0.0-cuda`
  - `caddy:2.11.9` compilé avec `xcaddy` + `github.com/mholt/caddy-ratelimit`
  - `prom/prometheus:v3.17.0`, `prom/node-exporter:v1.13.1`, `nvcr.io/nvidia/k8s/dcgm-exporter:4.2.3-4.1.1-ubuntu22.04`
- **Isolation sur VM partagée** :
  - `COMPOSE_PROJECT_NAME=invokeai-usere`
  - Ports dédiés configurables (`HTTPS_PORT=8443`, `HTTP_PORT=8080`) pour éviter toute collision avec d'autres groupes sur `80`/`443`.
  - `invokeai` n'expose **aucun port** en production ; Prometheus n'écoute que sur `127.0.0.1:9091` (accessible uniquement par tunnel SSH).
- **Stockage NFS** : les données persistantes (`./invokeai`) résident sur `/var/datalake/home/userE` (350+ Go libres) et non sur `/` (1,7 Go libres). `CONTAINER_UID=1002` aligne les permissions container/NFS.
- **Healthcheck Python** : `curl` étant absent de l'image officielle InvokeAI v7, le `healthcheck` utilise `python3` (`urllib.request`) sur `http://localhost:9090/api/v1/app/version`.
- **Gestion mémoire & VRAM (InvokeAI v7)** :
  - `max_cache_vram_gb: 24.0` et `max_cache_ram_gb: 24.0` (remplacent les anciennes clés dépréciées `ram`/`vram` en v7 ; suffisant pour SDXL 10-12 Go comme pour FLUX 16-20 Go tout en laissant ~22 Go libres sur la L40S partagée).
  - `device_working_mem_gb: 4.0` (confortable pour des générations en `1220x1080`).
  - `model_cache_keep_alive_min: 10` : déchargement automatique des modèles de la VRAM après 10 minutes d'inactivité.

---

## 2. Structure du dépôt

```text
invokeai-stack/
├── .env.example                 # Modèle de variables d'environnement (versions épinglées, domaine, ports)
├── .gitignore                   # Exclut .env et les données runtime (modèles, SQLite, images)
├── docker-compose.yml           # Stack complète de production (InvokeAI + Caddy + Monitoring)
├── docker-compose.bootstrap.yml # Override temporaire (1er démarrage uniquement via tunnel SSH)
├── caddy/
│   ├── Dockerfile               # Build multi-stage xcaddy + github.com/mholt/caddy-ratelimit
│   └── Caddyfile                # Reverse proxy HTTPS, headers sécurité, rate-limit, WS/SSE
├── invokeai/
│   └── invokeai.yaml            # Configuration InvokeAI v7 (multiuser, round_robin, VRAM/RAM, unload 10 min)
├── monitoring/
│   ├── prometheus.yml           # Cibles de scrape (prometheus, node-exporter, dcgm-exporter)
│   └── alerts.yml               # Règles d'alerte (DiskAlmostFull, GpuMemoryHighWhileIdle, GpuHot)
└── README.md
```

---

## 3. Prérequis & règles sur la VM partagée

- **VM** : Ubuntu 24.04, Docker + Docker Compose v2, NVIDIA Container Toolkit opérationnel, utilisateur membre du groupe `docker`.
- **Règles impératives sur la VM partagée** :
  - Ne **jamais** arrêter, modifier ou supprimer les conteneurs des autres groupes.
  - Ne **jamais** exécuter `docker system prune` (impact global sur les images des autres groupes).
  - Vérifier les ports libres (`ss -tulpn`) avant de modifier `HTTPS_PORT`/`HTTP_PORT` dans `.env`.
  - Toujours déployer dans `/var/datalake/home/userE/invokeai-stack` (ne rien stocker sur `/`).

---

## 4. Déploiement pas à pas

### Étape 1 — Préparer l'environnement

```bash
cd /var/datalake/home/userE/invokeai-stack
cp .env.example .env
# Adapter si nécessaire DOMAIN, ACME_EMAIL, HTTPS_PORT, CONTAINER_UID (id -u)
docker compose config --quiet
```

### Étape 2 — Bootstrap initial (1er démarrage uniquement)

Pour créer le compte **Administrateur** et installer les premiers modèles `.safetensors` **avant** d'exposer le service via Caddy :

1. Démarrer uniquement InvokeAI sur la boucle locale de la VM :
   ```bash
   docker compose -f docker-compose.yml -f docker-compose.bootstrap.yml up -d invokeai
   ```
2. Depuis votre poste local, ouvrir un tunnel SSH :
   ```bash
   ssh -L 9090:127.0.0.1:9090 userE@10.3.52.69
   ```
3. Ouvrir `http://127.0.0.1:9090` dans votre navigateur :
   - Créer le premier compte (**Administrateur**, mot de passe fort imposé par `strict_password_checking: true`).
   - Installer les modèles `.safetensors` validés (ex. SDXL ou FLUX) depuis le Model Manager (réservé à l'admin).
   - Créer les comptes utilisateurs standards pour l'équipe pédagogique.

### Étape 3 — Passage en production (Caddy HTTPS + Monitoring)

Une fois l'administrateur créé, repasser sur le fichier `docker-compose.yml` standard (ce qui **supprime** le port `127.0.0.1:9090` et démarre Caddy + Prometheus + exporters) :

```bash
docker compose up -d --build
docker compose ps
```

> **Ne jamais réutiliser `docker-compose.bootstrap.yml` après le 1er démarrage.**

### Vérifications rapides

```bash
# 1. Version & headers de sécurité via Caddy HTTPS
curl -sk -D - https://10.3.52.69:8443/api/v1/app/version

# 2. Statut multi-utilisateurs
curl -sk https://10.3.52.69:8443/api/v1/auth/status

# 3. Vérifier qu'InvokeAI (9090) n'est pas exposé directement sur l'hôte
ss -tulpn | grep -E ':(8443|8080|9090|9091)\b'
```

### Passage sur un domaine public (Let's Encrypt)

Si la stack est déployée derrière un nom de domaine public (ports 80/443 ouverts) :
1. Dans `.env` : définir `DOMAIN=invoke.votre-domaine.fr`, `ACME_EMAIL=admin@votre-domaine.fr`, `HTTPS_PORT=443`, `HTTP_PORT=80`.
2. Dans `caddy/Caddyfile` : commenter la ligne `tls internal`.
3. Relancer Caddy : `docker compose up -d --force-recreate caddy`.

---

## 5. Supervision (Prometheus, GPU & Alertes)

Prometheus n'est pas exposé publiquement (`127.0.0.1:9091`). Pour consulter l'interface Web (cibles, métriques, alertes) depuis votre poste :

```bash
ssh -L 9091:127.0.0.1:9091 userE@10.3.52.69
```
Puis ouvrir `http://127.0.0.1:9091` :
- **Targets** (`/targets`) : `prometheus`, `node-exporter`, `dcgm-exporter` doivent être `UP`.
- **Alertes configurées** (`monitoring/alerts.yml`, rétention 15 jours) :
  - `DiskAlmostFull` : espace disponible < 15 % pendant 5 min.
  - `GpuMemoryHighWhileIdle` : VRAM allouée > 12 Go avec utilisation GPU < 5 % pendant 15 min.
  - `GpuHot` : température GPU > 85 °C pendant 5 min.

---

## 6. Exploitation & maintenance

- **Installation de modèles** : uniquement des fichiers **`.safetensors`** (pas de `.ckpt`/pickle) et uniquement par l'administrateur.
- **Vérification du déchargement VRAM** : après une génération, observer la mémoire GPU avec `nvidia-smi`. Après 10 minutes d'inactivité (`model_cache_keep_alive_min: 10`), la VRAM occupée par le modèle est automatiquement libérée.
- **Sauvegardes** : sauvegarder périodiquement `/var/datalake/home/userE/invokeai-stack/invokeai` (contient `invokeai.yaml`, `databases/invokeai.db`, `models/`, `outputs/`). Pour une copie à froid cohérente de SQLite :
  ```bash
  docker compose stop invokeai
  tar -czf /var/datalake/home/userE/backup-invokeai-$(date +%F).tar.gz \
    -C /var/datalake/home/userE/invokeai-stack invokeai/invokeai.yaml invokeai/databases invokeai/outputs
  docker compose start invokeai
  ```
- **Purge des anciennes images** : toujours supprimer les images via l'interface Web ou l'API InvokeAI — **ne jamais supprimer manuellement les fichiers dans `invokeai/outputs/`**, sous peine de désynchroniser la base SQLite.
- **Logs & redémarrage** :
  ```bash
  docker compose logs -f invokeai
  docker compose logs -f caddy
  docker compose restart invokeai
  docker compose down   # arrête uniquement notre stack invokeai-usere
  ```
