# Journal des incidents

## INC-01 : dépôt Kubernetes inaccessible (403)
- Symptôme : apt update échoue avec 403 Forbidden sur pkgs.k8s.io.
- Cause racine : variable de version laissée au texte d'exemple (v1.NN) au lieu d'une version réelle.
- Solution appliquée : suppression du fichier de dépôt cassé, version détectée automatiquement via dl.k8s.io.
- En production : verrouiller la version dans un script ou un rôle Ansible plutôt que la saisir à la main.

## INC-02 : hook Gitleaks inopérant
- Symptôme : risque de blocage de tous les commits avec "unknown command".
- Cause racine : syntaxe de la commande incompatible avec la version 8.16 du paquet Debian.
- Solution appliquée : hook réécrit avec gitleaks protect --staged.
- En production : épingler la version de Gitleaks dans le pipeline et la tester avant déploiement.
