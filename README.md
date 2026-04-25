# 🎓 NoteScope — Dashboard PRONOTE

Visualisez vos notes PRONOTE : moyennes, statistiques, simulateur de notes.

**Stack :** Node.js + Express + [Pawnote](https://github.com/LiterateInk/Pawnote.js)

## Lancer en local

```bash
npm install
npm start
# → http://localhost:3000
```

## Déployer sur Render

1. Pousse ce projet sur GitHub
2. Va sur [render.com](https://render.com) → **New Web Service**
3. Connecte ton dépôt GitHub
4. Render détecte automatiquement `render.yaml`
5. Clique **Deploy** — c'est tout !

La variable `SESSION_SECRET` est générée automatiquement par Render.

## Fonctionnalités

- 🔐 Connexion avec tes identifiants PRONOTE (jamais stockés en base)
- 📊 Vue d'ensemble : moyenne générale, KPIs, graphiques
- 📚 Notes par matière avec détail de chaque note
- 🎯 Simulateur : calcule l'impact d'une future note
- 📈 Statistiques avancées : note max/min, médiane, écart-type, toi vs la classe

## Sécurité

- Les identifiants sont utilisés uniquement pour se connecter à PRONOTE
- Chaque requête API se reconnecte à PRONOTE (pas de stockage de session PRONOTE)
- Les sessions Express expirent après 24h
