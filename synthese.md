# Synthèse – Projet de conteneurisation B2

## 1. Architecture

L’infrastructure mise en place repose sur plusieurs conteneurs Docker orchestrés avec Docker Compose :

* Deux serveurs web (Nginx) : web1 et web2
* Une base de données PostgreSQL
* Un service de sauvegarde avec Restic
* Un load balancer Nginx

### Schéma de l’infrastructure :

```
             [ Load Balancer ]
                    |
        -------------------------
        |                       |
     [ Web 1 ]             [ Web 2 ]
        |
     [ PostgreSQL ]
        |
     [ Backup (Restic) ]
```

Les serveurs web affichent chacun une page différente et permettent de simuler une répartition de charge. La base de données est accessible depuis l’infrastructure et permet de stocker les données.

Le déploiement est effectué via un fichier `docker-compose.yml` permettant de lancer tous les services avec la commande :

```
docker compose up -d
```

---

## 2. Sauvegardes

Une stratégie de sauvegarde a été mise en place pour protéger les données de la base PostgreSQL.

La sauvegarde est réalisée avec la commande suivante :

```
docker exec -t projet-docker-db-1 pg_dumpall -c -U postgres > backup.sql
```

Cette commande permet de générer un fichier contenant l’ensemble des données de la base.

Un test de restauration a été effectué avec :

```
docker exec -i projet-docker-db-1 psql -U postgres < backup.sql
```

Le résultat montre que les données sont correctement restaurées malgré quelques messages non bloquants liés à des éléments déjà existants.

---

## 3. Sécurisation des sauvegardes

Les sauvegardes sont sécurisées grâce à l’utilisation de Restic, qui chiffre automatiquement les données via un mot de passe.

L’accès aux fichiers de sauvegarde est limité grâce aux permissions Linux :

```
chmod 700 backup/
```

Dans ce projet local, les services ne sont pas exposés publiquement, ce qui limite les risques d’accès non autorisé. Dans un environnement réel, l’utilisation de SSH permettrait de sécuriser les transferts.

---

## 4. Résilience et Load Balancer

Un load balancer Nginx a été mis en place pour répartir les requêtes entre les deux serveurs web.

La configuration permet de distribuer automatiquement le trafic entre web1 et web2.

La commande suivante permet de vérifier que tous les conteneurs sont actifs :

```
docker ps
```

Cette architecture permet d’assurer la continuité de service en cas de panne d’un serveur.

---

## 5. Simulation de panne

Un script Bash a été créé pour simuler une panne d’un serveur web :

```
./test_panne.sh
```

Ce script arrête temporairement le serveur web1 puis le redémarre après quelques secondes.

Lors des tests, le service est resté accessible grâce au load balancer, qui redirige les requêtes vers le serveur web2.

---

## 6. RTO et RPO

* **RTO (Recovery Time Objective)** : le service reste disponible immédiatement grâce au load balancer (RTO ≈ 0 seconde)
* **RPO (Recovery Point Objective)** : aucune perte de données observée grâce aux sauvegardes (RPO ≈ 0)

---

## 7. Améliorations possibles

Plusieurs améliorations peuvent être envisagées :

* Mise en place d’un système de monitoring (ex : Prometheus, Grafana)
* Automatisation complète des sauvegardes
* Réplication de la base de données
* Mise en place d’alertes en cas de panne

---

## Conclusion

Ce projet a permis de mettre en place une infrastructure conteneurisée complète incluant la gestion des services web, des données, des sauvegardes et de la résilience.

Les tests réalisés montrent que l’infrastructure est capable de résister à des pannes simples tout en garantissant la disponibilité du service et la sécurité des données.
