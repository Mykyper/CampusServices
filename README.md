# CampusServices – Projet Développement agile (A.U. 2026–2027)

Auteur : YAGBA Kipré Maurice · Module : Développement agile · Pr O. Zahour

## Contenu
- `v0.1/index.html` : incrément 1 (étudiant : dépôt, validations, suivi)
- `v0.2/index.html` : incrément 2 (+ vue agent, filtre, motif de refus au suivi)
- `jira/cartes-jira.csv` : cartes à importer dans Jira (Importer > CSV)
- `soutenance/CampusServices_Soutenance.pptx` : support de 12 min à adapter

## Lancement
Ouvrir `v0.1/index.html` ou `v0.2/index.html` dans un navigateur récent (double-clic). Aucune installation.

## Données et réinitialisation
Stockage : `localStorage` du navigateur (une clé par version). Jeu de départ chargé au premier lancement :
D-101 (MAT-101, Scolarité, Reçue), D-102 (MAT-102, Réussite, Reçue), D-103 (MAT-103, Scolarité, Validée).
Réinitialiser : bouton « Réinitialiser les données ». Première nouvelle demande : D-104.

## Versions (preuve)
```
git init && git add v0.1 && git commit -m "v0.1" && git tag v0.1
git add . && git commit -m "v0.2" && git tag v0.2
```
(À faire en respectant vos vrais sprints et commits par membre.)

## Tests
TA01 à TA08 du cahier des charges + TA09 (motif visible au suivi). Résultats à consigner dans le dossier.
