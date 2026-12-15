# EduGrade — Projet DevSecOps
# EduGrade — Chaîne DevSecOps sur Kubernetes

Portail de gestion des notes (administrateur, enseignant, étudiant) livré par une chaîne **DevSecOps** automatisée : le code est analysé, construit, signé puis déployé sur Kubernetes, avec des contrôles de sécurité à chaque étape.

Projet d'équipe réalisé à TEK-UP University (cycle ingénieur, module DevSecOps, novembre 2026), encadré par Mme Melek Ferchichi.

## En bref

| | |
|---|---|
| **Objectif** | Montrer une livraison sécurisée de bout en bout, du commit au cluster |
| **Application** | ackend Spring Boot 3.2.5 (Java 21, Maven), frontend React 19, MariaDB, authentification à deux facteurs |
| **Infrastructure** | 2 serveurs AWS EC2 décrits avec Terraform, cluster k3s |
| **CI** | Jenkins : build, analyse de code, scans de sécurité, SBOM, signature |
| **CD** | GitOps avec Argo CD |
| **Supervision** | Prometheus et Grafana |

## Architecture

```mermaid
flowchart LR
  A[GitHub] --> B[Jenkins CI]
  B --> C[Build Maven / npm]
  C --> D[SonarQube<br/>Quality Gate]
  D --> E[Trivy<br/>dépendances + images]
  E --> F[Syft SBOM]
  F --> G[OWASP ZAP]
  G --> H[Docker Hub<br/>+ signature Cosign]
  H --> I[Job edugarde-cd<br/>met à jour les tags Git]
  I --> J[Argo CD]
  J --> K[(k3s sur AWS<br/>frontend · backend · MariaDB)]
  K --> L[Prometheus / Grafana]
```

## Le pipeline CI (Jenkins)

1. **Checkout** du code depuis GitHub
2. **Build** du backend (Maven) et du frontend (npm)
3. **SonarQube** : analyse statique du code, avec une *Quality Gate* qui bloque la livraison
4. **Trivy** : recherche de vulnérabilités dans les dépendances, puis dans les images
5. **Docker build** multi-étapes (images Alpine légères)
6. **Syft** : génération du SBOM (liste des composants logiciels)
7. **OWASP ZAP** : test dynamique de sécurité
8. **Publication sur Docker Hub** et **signature des images avec Cosign**

## Le déploiement (GitOps)

Un second job Jenkins (`edugarde-cd`) met à jour les versions d'images dans le dépôt Git. **Argo CD** surveille ce dépôt et synchronise le cluster avec l'état décrit dans Git.

## Infrastructure et sécurité

Tout est décrit dans `infra/` avec **Terraform** et déployé sur AWS :

| Ressource | Détail |
|---|---|
| Instance EC2 master | Ubuntu 22.04, k3s (control plane), disque 30 Go gp3, installation par script `user_data` |
| Instance(s) EC2 worker | Ubuntu 22.04, disque 40 Go gp3, rejoint le master avec un jeton généré par Terraform |
| IP élastiques | Une par instance, pour garder la même adresse après un redémarrage |
| Groupe de sécurité `edugrade-sg` | SSH limité à une IP, trafic libre entre les nœuds (API k3s, VXLAN Calico), NodePort 30080 limité à l'adresse Tailscale |
| Volume EBS 20 Go (gp3) | Données persistantes de Jenkins et SonarQube, protégé contre la suppression (`prevent_destroy`) |

- **Accès restreint** : aucun service n'est ouvert à tout Internet. L'administration passe par SSH depuis une seule IP et par le réseau privé **Tailscale**
- **Jenkins** : 4 rôles (un par membre), secrets chiffrés et masqués dans les journaux
- **Kubernetes** : réseau **Calico**, NetworkPolicy sur le frontend et le backend, requêtes et limites de ressources
- **Kyverno** installé pour le contrôle d'admission

## Résultats observés

- Pipeline exécuté de bout en bout, application déployée et validée (double authentification comprise)
- SonarQube : 0 vulnérabilité détectée
- OWASP ZAP : 0 alerte élevée, 2 moyennes, 6 faibles
- Argo CD : application *Synced* sur `main`, ressources déployées (backend, frontend, MariaDB)
- Infrastructure reconstruite à partir du code Terraform

## Captures

### Architecture DevSecOps
![Architecture DevSecOps d'EduGrade](docs/images/Screenshot%20from%202026-11-18%2012-44-56.png)
*Du code source à la supervision : pipeline CI, GitOps, cluster k3s protégé par NetworkPolicy, Kyverno, Falco et Grafana (architecture cible de l'équipe).*

### Infrastructure as Code — Terraform apply
![Terraform apply](docs/images/Screenshot%20from%202026-11-06%2014-30-21.png)

*`terraform apply` : création des instances EC2 (master et worker), des IP élastiques, du groupe de sécurité et du volume EBS de données.*

### Gestion des rôles Jenkins — définition des rôles
![Définition des rôles Jenkins](docs/images/Screenshot%20from%202026-11-15%2022-05-05.png)
*Plugin Role Strategy : 4 rôles globaux (`admin`, `app-developer`, `ci-engineer`, `cd-engineer`), chacun avec ses propres permissions sur Jenkins.*

### Gestion des rôles Jenkins — attribution aux membres
![Attribution des rôles aux membres](docs/images/Screenshot%20from%202026-11-15%2022-02-51.png)
*Chaque membre de l'équipe reçoit un rôle selon son domaine : administration, application, CI ou CD.*

### Pipeline CI — build n°30 dans Jenkins
![Pipeline Jenkins CI](docs/images/Screenshot%20from%202026-11-15%2022-27-19.png)
*Les 11 étapes réussies : Maven, npm, SonarQube, Quality Gate, Docker build, Trivy (fichiers et images), SBOM Syft, OWASP ZAP, publication et signature des images.*

### Déploiement continu — job `edugarde-cd`
![Job Jenkins CD](docs/images/Screenshot%20from%202026-11-21%2002-25-49.png)
*Le job récupère le dépôt GitOps, met à jour les tags d'images puis pousse le commit.*

### Application dans Argo CD
![Argo CD](docs/images/Screenshot%20from%202026-11-23%2002-09-21.png)
*Application `edugarde` synchronisée avec Git : backend, frontend et MariaDB (Deployments, ReplicaSets, pods, Services, Ingress, NetworkPolicy).*

### Application — page de connexion
![Connexion à EduGrade](docs/images/Screenshot%20from%202026-11-23%2003-05-50.png)
*Page de connexion avec authentification à deux facteurs.*

### Supervision — tableau de bord Grafana
![Tableau de bord Grafana](docs/images/Screenshot%20from%202026-11-23%2010-59-40.png)
*Tableau de bord Grafana du cluster : consommation CPU et mémoire, état des pods.*


## Structure du dépôt

| Dossier | Contenu |
|---|---|
| `app/` | Backend Spring Boot, frontend React, `docker-compose.yml` |
| `infra/` | Code Terraform et scripts d'amorçage k3s et Jenkins + SonarQube en Docker sur le worker  |
| `gitops/` | Manifestes Kubernetes suivis par Argo CD |
| `Jenkinsfile` | Définition du pipeline CI |
| `Jenkinsfile_cd` | Définition du pipeline CD |
| `observability/`, `db/`, `docs/` | Politiques du pipeline, supervision, base de données, documentation |

## Lancer l'application en local

```bash
cd app
cp .env.example .env     # renseigner les valeurs (non versionné)
docker compose up --build
```

## Équipe

Houssem Ben Khammou · Sarra Ghliss · Eya Hamdi · Khalil Hnich

Chaque membre a travaillé sur un domaine (application, CI, infrastructure et GitOps, supervision), avec une branche par tâche et des pull requests relues.

## Limites connues et pistes d'amélioration

Le rapport du projet en dresse la liste : rendre Trivy et ZAP bloquants, protéger l'API par vérification du JWT, exécuter les conteneurs en non-root, appliquer les politiques Kyverno (vérification des signatures), chiffrer les secrets avec SealedSecrets, ajouter Loki et Falco pour la détection.
