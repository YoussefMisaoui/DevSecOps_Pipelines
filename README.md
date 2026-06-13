# Projet DevSecOps - Pipelines CI/CD securises

Ce depot regroupe le travail DevSecOps realise autour d'une application **Zero-Trust Vault**. Il presente une chaine de livraison complete, depuis les controles de qualite jusqu'au deploiement, avec une attention particuliere portee a l'automatisation, a la securite applicative et a la collecte de preuves.

## Objectifs du projet

- Automatiser les etapes CI/CD : lint, tests, analyse statique, construction d'images, scans de securite, DAST et deploiement.
- Integrer des outils DevSecOps comme SonarQube, Trivy, OWASP ZAP, Filebeat, Elasticsearch et Kibana.
- Fournir une base executable avec backend, frontend, bot SecOps, Docker Compose et manifests Kubernetes.
- Documenter les resultats avec des captures d'ecran et des rapports exploitables.

## Structure du depot

```text
.
|-- app/                 # Backend applicatif
|-- frontend/            # Interface utilisateur
|-- secops-bot/          # Bot d'alerte et d'automatisation SecOps
|-- Pipeline1/           # Qualite, lint et tests unitaires
|-- Pipeline2/           # SAST, qualite du code et controles de dependances
|-- Pipeline3/           # Build Docker et scan d'images
|-- Pipeline4/           # DAST, supervision et journalisation
|-- Pipeline5/           # Deploiement et automatisation
|-- docker/              # Configuration Docker
|-- kubernetes/          # Manifests Kubernetes
|-- screenshots/         # Preuves visuelles des executions
|-- scripts/             # Scripts de build, scan et deploiement
|-- .gitlab-ci.yml       # Pipeline CI/CD GitLab
|-- docker-compose.yml   # Environnement local ou de demonstration
`-- README.md
```

## Vue d'ensemble des pipelines

| Dossier | Role | Objectif |
| --- | --- | --- |
| `Pipeline1/` | CI et qualite | Installer les dependances, lancer le lint, executer les tests et produire la couverture. |
| `Pipeline2/` | SAST et controles securite | Analyser le code avec SonarQube et verifier les secrets ou dependances sensibles. |
| `Pipeline3/` | Conteneurisation | Construire les images Docker et les scanner avec Trivy. |
| `Pipeline4/` | DAST et monitoring | Tester l'application avec OWASP ZAP et collecter les logs via la stack ELK. |
| `Pipeline5/` | Deploiement | Deployer avec Docker Compose ou Kubernetes et automatiser les controles SecOps. |

## Demarrage rapide

Depuis la racine du depot :

```bash
./scripts/build-images.sh
./scripts/security-scan.sh
docker compose up -d
```

Pour deployer sur Kubernetes :

```bash
kubectl apply -k kubernetes/
```

## Preuves et rapports

Les captures d'ecran attendues sont decrites dans `screenshots/README.md`. Elles servent a documenter l'execution des pipelines, les resultats des scans, le deploiement et la supervision.

Les rapports presents a la racine du depot completent ces preuves et permettent de presenter les resultats du projet.

## Contribution

- Decrire clairement les changements dans chaque Pull Request.
- Ajouter ou mettre a jour les captures d'ecran lorsqu'un pipeline, un scan ou un deploiement est modifie.
- Verifier les scripts localement avant de pousser une nouvelle version.
