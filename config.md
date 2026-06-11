# synthese 

## Architecture 



### verifier la version du docker 
```
docker --version
docker compose version
```

### Création du projet 

```
mkdir projet-docker
cd projet-docker
```

### Création des dossier web

```
mkdir web1 web2
```

### web 1
```
echo "<h1>Serveur Web 1</h1>" > web1/index.html
```
### web 2
```
echo "<h1>Serveur Web 2</h1>" > web2/index.html
```
### Création du docker-compose
```
nano docker-compose.yml
```

```
version: '3'

services:
  web1:
    image: nginx
    volumes:
      - ./web1:/usr/share/nginx/html
    ports:
      - "8081:80"

  web2:
    image: nginx
    volumes:
      - ./web2:/usr/share/nginx/html
    ports:
      - "8082:80"

  db:
    image: postgres
    environment:
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
```
### Lancer tout 
```
docker compose up -d
```

## étape 2 : sauvegarde(backeup)

### Ajouter un service backup

Dans ton docker-compose.yml, ajouter :
```
  backup:
    image: restic/restic
    volumes:
      - ./backup:/backup
    environment:
      - RESTIC_PASSWORD=monpassword
    command: backup /backup
```
### Sauvegarder la base
```
docker exec -t <nom_du_conteneur_db> pg_dumpall -c -U postgres > backup.sql
```

## étape 3 : sécuriser les sauvegarde 
### Chiffrement
utilisation de Restic:
```
RESTIC_PASSWORD=monpassword
```
### Accès sécurisé

Docker Local:
- accès limité au conteneur
- pas exposé publiquement

### limite l’accès au dossier
```
chmod 700 backup/
```

## Étape 4 – Load Balancer Nginx

### Crée la config Nginx
```
mkdir nginx-lb
nano nginx-lb/nginx.conf
```
```
events {}

http {
    upstream backend {
        server web1:80;
        server web2:80;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
        }
    }
}
```
### Modification du docker-compose
```  loadbalancer:
    image: nginx
    volumes:
      - ./nginx-lb/nginx.conf:/etc/nginx/nginx.conf
    ports:
      - "8080:80"
    depends_on:
      - web1
      - web2
```

## Étape 5 – Simulation de panne

### Crée un script de panne:
```
nano test_panne.sh
```
```
#!/bin/bash

echo "Simulation de panne du serveur web1..."

docker stop projet-docker-web1-1

echo "Serveur web1 arrêté"
echo "Attente de 5 secondes..."

sleep 5

echo "Redémarrage du serveur web1..."

docker start projet-docker-web1-1

echo "Serveur web1 redémarré"
```
### Rendre le script exécutable
```
chmod +x test_panne.sh
```
### Lance le test
```
./test_panne.sh
```