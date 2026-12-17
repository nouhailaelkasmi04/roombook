# RoomBook

API de réservation de salles conteneurisée avec Docker Compose.

## Lancement en 3 commandes

```bash
cp .env.example .env
docker compose up -d --build
curl http://localhost:8000/salles

---

### Vérifie le contenu de tes fichiers avant de lancer

Assure-toi que :

- **`compose.yaml`** est bien celui que je t'ai donné (avec les 5 services, les 2 réseaux, les healthchecks, le profil `outils`).
- **`.env`** contient bien `DOCKERHUB_USER=...` (sinon l'image `${DOCKERHUB_USER}/roombook-api:1.0` ne se résoudra pas).
- **`db/init.sql`** et **`proxy/default.conf`** et **`api/app.py`** / **`requirements.txt`** sont exactement ceux du PDF.

---

### Maintenant, lance le projet

Dans ton terminal PowerShell, place-toi dans `roombook` :

```powershell
cd C:\Users\dell\Desktop\Tp-docker-compose\roombook
docker compose up -d --build