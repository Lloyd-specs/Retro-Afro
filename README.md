# Élégance Mixte — Site Web & Système de Gestion
## Projet Tutoré YSEM 2025-2026

### Structure du projet

```
salon-website/
├── index.html    ← Site public (Accueil, Services, Réservation, À propos, Contact)
├── admin.html    ← Tableau de bord administrateur
└── README.md     ← Ce fichier
```

### Comment utiliser

1. **Ouvrir le site** : Double-cliquez sur `index.html` dans votre navigateur
2. **Ouvrir l'admin** : Double-cliquez sur `admin.html` ou cliquez "Retour au site" depuis l'admin
3. **Tester une réservation** : Allez sur la page Réservation, remplissez le formulaire
4. **Voir la réservation** : Ouvrez `admin.html` — elle apparaît dans le tableau de bord

### Données de démonstration

Dans l'admin, allez dans **Paramètres** → cliquez **"Charger les données de démo"** pour pré-remplir le système avec des réservations et messages fictifs.

### Fonctionnalités

**Site public (index.html)**
- Page Accueil avec présentation du salon
- Page Services avec 20 prestations et filtres par catégorie (Femme/Homme/Enfant/Soins)
- Page Réservation avec formulaire complet
- Page À propos avec valeurs du salon
- Page Contact avec formulaire de message
- Design responsive (mobile, tablette, desktop)
- Tarifs en FCFA adaptés au marché camerounais

**Administration (admin.html)**
- Tableau de bord avec statistiques
- Gestion des réservations (confirmer, annuler, terminer)
- Gestion des services (ajouter, modifier, supprimer)
- Messages clients
- Paramètres du salon

### Technologies utilisées

- HTML5 sémantique
- CSS3 (Custom Properties, Flexbox, Grid, Media Queries)
- JavaScript vanilla (ES6+)
- localStorage pour la persistance des données
- Google Fonts (Cormorant Garamond, Outfit)

### Déploiement gratuit

**Option 1 — GitHub Pages (recommandé)**
1. Créer un compte GitHub
2. Créer un nouveau repository "elegance-mixte"
3. Uploader les fichiers index.html et admin.html
4. Settings → Pages → Source: main branch
5. Le site sera accessible à `https://votre-username.github.io/elegance-mixte`

**Option 2 — Netlify**
1. Aller sur netlify.com
2. Glisser-déposer le dossier contenant les fichiers
3. Le site est en ligne en 30 secondes

### Personnalisation

Pour modifier les informations du salon (nom, adresse, téléphone), recherchez et remplacez dans `index.html` :
- "Élégance Mixte" → votre nom de salon
- "Quartier Bastos" → votre adresse
- "+237 6XX XXX XXX" → votre numéro
- "contact@elegancemixte.cm" → votre email

### Perspectives d'avenir (hors périmètre projet tutoré)

- Application mobile native (React Native / Flutter)
- Backend avec base de données (Node.js + MongoDB ou PHP + MySQL)
- Notifications SMS via API (Twilio ou Orange API)
- Paiement en ligne via Orange Money / MTN MoMo API
- Système de fidélité client
