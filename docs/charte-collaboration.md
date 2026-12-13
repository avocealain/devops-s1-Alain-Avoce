
# Charte de collaboration

## 1. Convention de nommage des branches
La branche principale est  `main`.

Les branches de fonctionnalité utilisent :
`feature/nom-fonctionnalite`

Les branches de correction utilisent :
`fix/nom-correction`

Les branches de documentation utilisent :
`docs/nom-documentation`

## 2. Règles de commits

- Chaque commit doit correspondre à une modification précise.
- Les messages doivent être courts, explicites et compréhensibles.
- Les messages commencent par un préfixe adapté :
  - feat : nouvelle fonctionnalité
  - fix : correction
  - docs : documentation
- Éviter les commits regroupant plusieurs modifications sans rapport.

//Pour le deuxieme commit

## 3. Critères de revue

Avant toute fusion :
- Vérifier la qualité et la lisibilité du code.
- Vérifier que les modifications répondent à l'objectif.
- Contrôler les noms et les messages des commits.
- Vérifier l'absence de secrets ou de données sensibles.

## 4. Traitement des conflits

- Identifier les fichiers concernés.
- Examiner les modifications de chaque branche.
- Résoudre les conflits dans VS Code.
- Vérifier le résultat avant de continuer.
- Ajouter les fichiers corrigés et créer un commit si nécessaire.

## 5. Definition de Terminé

Une tâche est considérée comme terminée lorsque :
- Toutes les exigences sont satisfaites.
- Les modifications ont été vérifiées.
- Les commits sont clairs et atomiques.
- La revue a été effectuée.
- La branche a été fusionnée dans `main`.
- Aucune information sensible n'est exposée.
