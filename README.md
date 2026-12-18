# Intro Cloud — Sujet E : Déploiement d'InvokeAI sur VM GPU partagée (5A EPF)

**Équipe** : Guillaume de Montgolfier, Mahmoud Mahmoud, Aichetou Ba, Minh Bui, Oscar Hunaut

Ce dépôt regroupe l'**étude de faisabilité** (technique, opérationnelle, FinOps et risques) ainsi que la **stack Docker Compose complète, testée et fonctionnelle** pour déployer **InvokeAI v7.0.0** en mode multi-utilisateurs sur la VM GPU partagée de l'école (`NVIDIA L40S 46 Go VRAM`, Ubuntu 24.04.5 LTS).

---

## Contenu du dépôt

| Dossier / Fichier | Description |
|---|---|
| [`invokeai-stack/`](./invokeai-stack/) | Stack Docker Compose complète (InvokeAI v7.0.0-cuda + Caddy 2.11.9 `xcaddy` rate-limit + Prometheus / DCGM Exporter / Node Exporter) |
| [`invokeai-stack/README.md`](./invokeai-stack/README.md) | Guide complet de déploiement, bootstrap SSH, passage en prod, supervision et exploitation |
| [`Guillaume de Montgolfier _MahmoudMahmoud AICHETOU BA mINH BUI Oscar hunaut.docx`](./Guillaume%20de%20Montgolfier%20_MahmoudMahmoud%20AICHETOU%20BA%20mINH%20BUI%20Oscar%20hunaut.docx) | Étude de faisabilité complète mise à jour avec les résultats réels du déploiement |
| [`Guillaume de Montgolfier _MahmoudMahmoud AICHETOU BA mINH BUI Oscar hunaut.pdf`](./Guillaume%20de%20Montgolfier%20_MahmoudMahmoud%20AICHETOU%20BA%20mINH%20BUI%20Oscar%20hunaut.pdf) | Version PDF de l'étude de faisabilité |

---

## Points clés vérifiés sur la VM GPU de l'école

- **Isolation & sécurité** : versions épinglées (aucun `:latest`), `multiuser: true` + `strict_password_checking: true`, file d'attente équitable `session_queue_mode: round_robin`, aucun port direct sur `invokeai` (exposé uniquement via Caddy HTTPS sur port dédié `8443`), en-têtes de sécurité (`HSTS`, `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `-Server`), rate-limiting par route (`30/min` auth, `60/min` enqueue, `600/min` UI).
- **Gestion GPU / VRAM partagée** : `max_cache_vram_gb: 24.0`, `max_cache_ram_gb: 24.0`, `device_working_mem_gb: 4.0`, et libération automatique de la VRAM après 10 minutes d'inactivité (`model_cache_keep_alive_min: 10`).
- **Stockage & healthcheck** : persistance sur NFS (`/var/datalake/home/userE/invokeai`, 350+ Go libres) avec alignement UID (`CONTAINER_UID=1002`) ; `healthcheck` écrit en Python (`urllib.request`) car `curl` est absent de l'image officielle v7.
- **Supervision locale** : Prometheus v3.17.0 (rétention 15j, lié uniquement à `127.0.0.1:9091` via tunnel SSH) + NVIDIA DCGM Exporter + Node Exporter + alertes (`DiskAlmostFull`, `GpuMemoryHighWhileIdle`, `GpuHot`).
- **Validation bout-en-bout** : installation de `Juggernaut XL v9` (`.safetensors`) et génération d'images validée en direct sur la L40S via Caddy HTTPS.

---

## Démarrage rapide

Voir le guide détaillé dans [`invokeai-stack/README.md`](./invokeai-stack/README.md) :

```bash
cd invokeai-stack
cp .env.example .env

# 1. Premier démarrage uniquement (bootstrap Admin + modèles via tunnel SSH 9090)
docker compose -f docker-compose.yml -f docker-compose.bootstrap.yml up -d invokeai

# 2. Passage en production (Caddy HTTPS + Monitoring Prometheus)
docker compose up -d --build
```
