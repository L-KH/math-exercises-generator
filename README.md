# Générateur d'exercices de mathématiques

Une application React pour s'entraîner en mathématiques avec des exercices générés, des cours et un examen de pratique.

## Ce que propose l'application

- Des exercices de développement et factorisation, puissances, racines carrées, équations et inéquations, repérage dans le plan et équation d'une droite.
- Des pages de cours, séries d'exercices et défis pour les sujets disponibles.
- Un générateur d'examen de mathématiques d'une heure, noté sur 20 points.
- Un simulateur de classe accessible depuis la page d'accueil.

Depuis l'accueil, choisissez un sujet puis ouvrez les **Exercices** ou le **Cours**. Les pages d'exercices génèrent de nouvelles questions; la page **Examen** crée un sujet de pratique.

## Démarrer en local

Prérequis : Node.js et npm.

```sh
npm ci
npm start
```

Ouvrez ensuite [http://localhost:3000](http://localhost:3000).

## Développement

- `npm test` lance les tests Create React App en mode interactif.
- `npm run build` produit une version de production dans `build/`.
- `src/App.js` définit les routes; les composants des générateurs d'exercices se trouvent dans `src/`.
- `src/ExamData.js` contient la génération des données de l'examen.

Les questions sont générées pour l'entraînement. Vérifiez les résultats avant de les utiliser comme corrigé officiel.
