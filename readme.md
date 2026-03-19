# Projet FastAPI + Vue.js + Traefik (Docker)

## Lancement du Projet

### Prérequis
- Docker

### Démarrage
Pour lancer tous les services, exécutez la commande suivante à la racine du projet :

```bash
docker compose up -d --build
```

---

## Accès aux Services

Une fois les conteneurs démarrés, vous pouvez accéder aux services via les URLs suivantes :
- Frontend : http://app.localhost
- Backend : http://api.localhost
- Documentation API : http://api.localhost/docs
- Traefik Dashboard : http://localhost:8080

---

## Développement & Live Reload

Les volumes sont configurés pour permettre le rechargement à chaud (Hot Reload) :
- **Backend** : Les modifications dans `./backend` déclenchent le restart d'Uvicorn.
- **Frontend** : Les modifications dans `./frontend` déclenchent le HMR de Vite.

---

## Arrêt

Pour arrêter les services :

```bash
docker compose down
```

Pour supprimer également les volumes (attention, efface les données de la DB) :

```bash
docker compose down -v
```
