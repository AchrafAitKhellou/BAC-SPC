# Bac SPC Focus

Application mobile-first pour organiser les révisions du 2BAC Sciences Physiques au Maroc.

## Fonctionnalités

- Planning hebdomadaire éditable et séances validables
- Minuteur Pomodoro 2h avec les modes Compréhension et Exercices longs
- Suivi complet du programme 2BAC SPC avec statuts et notes personnelles
- Statistiques, progression par matière et graphique hebdomadaire
- Mode clair/sombre sauvegardé
- Export/import JSON et réinitialisation avec confirmation

## Lancement

Depuis la racine du projet :

```powershell
npx --yes http-server . -p 4173 -c-1
```

Puis ouvrir `http://localhost:4173/index.html`.

Les données sont enregistrées automatiquement dans le `localStorage` du navigateur.
