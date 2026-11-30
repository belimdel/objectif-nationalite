# Objectif nationalité

Application web pour préparer la naturalisation française : l'examen civique (QCM de 40 questions) et l'entretien d'assimilation en préfecture.

- Fiches de cours sur les 5 thèmes officiels, plus une fiche sur l'entretien
- 247 questions de connaissance tirées de la liste officielle et 20 mises en situation
- Cartes de mémorisation avec répétition espacée, QCM, examen blanc chronométré
- Simulateur d'entretien oral (questions lues à voix haute, chrono, réponses personnelles)

## Fonctionnement

- Un seul fichier `index.html`, sans dépendance ni étape de build.
- Installable sur l'écran d'accueil (PWA) et utilisable hors ligne grâce à `sw.js`.
- Les données (progression, réponses, repères) sont stockées dans le `localStorage` du téléphone, jamais envoyées à un serveur. Une sauvegarde et une restauration sont proposées dans l'onglet Progrès.

## Mettre à jour

Après chaque modification de `index.html`, changer la constante `VERSION` dans `sw.js` (par exemple `natfr-v2`) pour que les téléphones récupèrent la nouvelle version.

Application de préparation non officielle. Sources : formation-civique.interieur.gouv.fr, service-public.fr.
