# Captures d'ecran - Preuves visuelles

Ce dossier contient les captures d'ecran utilisees pour documenter les pipelines, les analyses de securite, les deploiements et la supervision du projet.

## Convention de nommage

Utiliser le format suivant :

```text
NN-description.png
```

`NN` correspond a l'ordre d'apparition de la capture dans le rapport ou la demonstration.

## Captures recommandees

- `01-pipeline-overview.png` : vue d'ensemble du pipeline CI/CD.
- `02-sonarqube-issues.png` : resultats ou tableau de bord SonarQube.
- `03-trivy-results.png` : scan de vulnerabilites realise avec Trivy.
- `04-zap-dast.png` : rapport DAST genere par OWASP ZAP.
- `05-kibana-logs.png` : logs ou tableau de bord Kibana.
- `06-docker-services.png` : etat des services Docker.
- `07-k8s-workloads.png` : pods, deployments ou services Kubernetes.
- `08-secops-bot-alert.png` : exemple d'alerte emise par le bot SecOps.
- `09-incident-workflow.png` : parcours d'alerte et de reponse a incident.

## Bonnes pratiques

- Recadrer les images pour garder uniquement les informations utiles.
- Masquer les donnees sensibles : jetons, mots de passe, cles, adresses privees ou identifiants.
- Privilegier le format PNG pour conserver une bonne lisibilite.
- Donner un nom explicite a chaque fichier afin de faciliter sa reutilisation dans les rapports.
