# TerranoKidsFind - Sécurité Familiale

Application complète de sécurité familiale pour la surveillance et la protection des enfants.

## Versions Disponibles

### Version Complète (`index.html`)
- Interface complète avec tous les modules
- Authentification et gestion utilisateur
- Alertes SOS avancées
- Gestion des zones sûres
- Contacts d'urgence
- Module Premium
- Page de contact entreprise
- PWA avec support offline

### Version Simplifiée (`terrano-simple.html`)
- Interface épurée centrée sur l'essentiel
- Authentification parents uniquement
- Dashboard principal avec vue d'ensemble
- Gestion des profils d'enfants (CRUD)
- Carte de localisation avec positions simulées
- Zones de sécurité basiques
- Historique des déplacements
- Centre d'alertes

## Démarrage Rapide

### Installation
```bash
# Cloner le repository
git clone https://github.com/votre-username/TerranoKidsFind.git
cd TerranoKidsFind

# Lancer un serveur local
python -m http.server 8000
```

### Accès
- Version complète : `http://localhost:8000/index.html`
- Version simplifiée : `http://localhost:8000/terrano-simple.html`

### Identifiants de démo
- Email : `parent@demo.fr`
- Mot de passe : `demo123`

## Fonctionnalités

### Implémentées
- **Authentification sécurisée** avec démo
- **Dashboard interactif** avec statistiques temps réel
- **Gestion des enfants** (ajouter, modifier, supprimer)
- **Cartes interactives** avec Leaflet.js
- **Géolocalisation simulée** avec marqueurs
- **Système d'alertes** avec notifications toast
- **Historique des déplacements** avec filtres
- **Zones de sécurité** avec gestion CRUD
- **Contacts d'urgence** organisés par catégories
- **Interface responsive** mobile/tablet/desktop
- **PWA ready** avec manifest et service worker

### En cours
- Intégration backend Firebase
- Notifications push réelles
- Géofencing avancé
- Chat familial temps réel

## Technologies

- **Frontend** : HTML5, CSS3, JavaScript ES6+
- **Cartes** : Leaflet.js + OpenStreetMap
- **Icons** : Font Awesome 6.4.0
- **PWA** : Service Worker, Web App Manifest
- **Responsive** : CSS Grid, Flexbox
- **Déploiement** : Netlify ready

## Structure du Projet

```
TerranoKidsFind/
├── index.html              # Version complète
├── terrano-simple.html     # Version simplifiée
├── manifest.json          # PWA manifest
├── _headers               # Netlify headers
├── _redirects            # Netlify redirects
├── build-netlify.js      # Script de build
├── netlify.toml          # Config Netlify
├── package.json          # Dépendances
└── README.md            # Documentation
```

## Déploiement

### Netlify (Recommandé)
```bash
# Build automatique configuré
npm run build:netlify

# Ou déploiement direct des fichiers statiques
# Glisser-déposer le dossier sur netlify.com
```

### Autres plateformes
- **Vercel** : Compatible avec déploiement statique
- **GitHub Pages** : Hébergement gratuit
- **Firebase Hosting** : Intégration future prévue

## Sécurité

- Chiffrement des données sensibles
- Authentification sécurisée
- Headers de sécurité configurés
- Validation côté client et serveur
- Conformité RGPD

## Compatibilité

- **Navigateurs** : Chrome 80+, Firefox 75+, Safari 13+, Edge 80+
- **Mobile** : iOS 13+, Android 8+
- **PWA** : Installation sur mobile et desktop
- **Offline** : Fonctionnalités de base disponibles

## Contribution

1. Fork le projet
2. Créer une branche feature (`git checkout -b feature/AmazingFeature`)
3. Commit les changements (`git commit -m 'Add AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## Licence

Ce projet est sous licence MIT - voir le fichier [LICENSE](LICENSE) pour plus de détails.

## Contact

- **Email** : support@terranokids.fr
- **Site web** : https://terranokids.fr
- **Support** : 24/7 pour les utilisateurs Premium

## Roadmap

### Version 2.0
- [ ] Backend Firebase complet
- [ ] Notifications push natives
- [ ] Chat familial temps réel
- [ ] Géofencing avancé
- [ ] API mobile native

### Version 3.0
- [ ] IA pour détection d'anomalies
- [ ] Intégration IoT (montres connectées)
- [ ] Analytics avancées
- [ ] Multi-langues

---

**TerranoKidsFind** - La sécurité familiale réinventée 

- **Nom**: TerranoKidsFind
- **Style**: Moderne, professionnel, interface simple et intuitive
- **Couleurs principales**: 
  - Bleu (#1E90FF)
  - Vert (#32CD32) 
  - Blanc (#FFFFFF)
- **Langue**: Français avec support multilingue
- **Icône**: Radar + silhouette parent-enfant

## ⚙️ Fonctionnalités Principales

### ✅ Implémentées
1. **Authentification sécurisée**
   - Connexion/inscription avec email et mot de passe
   - Support d'authentification biométrique
   - Vérification par téléphone
   - Récupération de mot de passe

2. **Système de design**
   - Composants UI réutilisables (Button, Input)
   - Thème adaptatif (clair/sombre)
   - Typographie et couleurs cohérentes
   - Gestion d'état avec Context API

3. **Navigation**
   - Navigation par onglets
   - Flux d'authentification
   - Écran d'onboarding
   - Navigation en pile pour chaque section

4. **Services de base**
   - Service d'authentification
   - Service de localisation
   - Service de notifications
   - Gestion des erreurs

### 🚧 En cours de développement
1. **Localisation GPS**
   - Suivi en temps réel
   - Historique des trajets (30 jours)
   - Carte interactive

2. **Zones de sécurité (Géofencing)**
   - Création de zones sûres
   - Alertes automatiques

3. **Alerte SOS / Bouton Panique**
   - Bouton d'urgence
   - Notifications push + SMS/email

4. **Communication familiale**
   - Chat sécurisé
   - Messages vocaux
   - Stickers

## 🛠️ Stack Technique

- **Frontend**: React Native 0.72.4 avec Expo 49
- **Langage**: TypeScript 5.1.3
- **Navigation**: React Navigation 6
- **State Management**: React Context API
- **Cartes**: React Native Maps
- **Backend**: Firebase (configuration à venir)
- **Notifications**: Expo Notifications
- **Sécurité**: Expo Secure Store, React Native Encrypted Storage
- **Authentification**: Expo Local Authentication (biométrie)

## 📁 Structure du Projet

```
src/
├── components/          # Composants UI réutilisables
│   ├── Button.tsx      # Bouton personnalisé
│   └── Input.tsx       # Input avec validation
├── contexts/           # Providers de contexte global
│   ├── AuthContext.tsx
│   ├── LocationContext.tsx
│   ├── NotificationContext.tsx
│   └── ThemeContext.tsx
├── hooks/              # Hooks personnalisés
│   └── useLocationTracking.ts
├── navigation/         # Configuration de navigation
│   ├── AppNavigator.tsx
│   ├── AuthNavigator.tsx
│   └── MainTabNavigator.tsx
├── screens/            # Écrans de l'application
│   ├── auth/          # Écrans d'authentification
│   │   ├── LoginScreen.tsx
│   │   ├── RegisterScreen.tsx
│   │   ├── ForgotPasswordScreen.tsx
│   │   └── VerifyPhoneScreen.tsx
│   ├── LoadingScreen.tsx
│   ├── OnboardingScreen.tsx
│   └── PremiumScreen.tsx
├── services/           # Services API et logique métier
│   ├── authService.ts
│   ├── locationService.ts
│   └── notificationService.ts
├── types/              # Définitions TypeScript
│   └── index.ts
├── constants/          # Constantes de l'application
│   └── index.ts
└── utils/              # Fonctions utilitaires
    └── index.ts
```

## 🚀 Installation et Démarrage

### Prérequis
- Node.js (v16 ou v18 recommandé)
- npm ou yarn
- Expo CLI installé globalement
- Android Studio ou Xcode (pour les simulateurs)
- Appareil physique avec Expo Go

### Installation

1. **Cloner le projet**
   ```bash
   cd e:\TerranoFindKids
   ```

2. **Installer les dépendances**
   ```bash
   npm install
   ```

3. **Installer Expo CLI globalement (si nécessaire)**
   ```bash
   npm install -g @expo/cli
   ```

4. **Démarrer le serveur de développement**
   ```bash
   npm start
   # ou
   npx expo start
   ```

5. **Tester l'application**
   - Scannez le QR code avec Expo Go (Android/iOS)
   - Ou utilisez un simulateur/émulateur

### Commandes disponibles

```bash
npm start          # Démarrer le serveur de développement
npm run android    # Lancer sur Android
npm run ios        # Lancer sur iOS
npm run web        # Lancer sur web (si configuré)
npm test           # Lancer les tests
npm run test:watch # Tests en mode watch
```

## 💰 Modèle Économique

### Version Gratuite
- Suivi GPS en temps réel
- 2 zones de sécurité
- Alertes SOS
- 1 enfant maximum

### Version Premium (9,99€/mois)
- Historique illimité
- Zones de sécurité illimitées
- Écoute environnementale
- Enfants illimités
- Statistiques avancées
- Support prioritaire
- Contrôle d'applications
- Filtrage d'appels

## 🔐 Sécurité et Confidentialité

- Chiffrement SSL/TLS de toutes les données
- Authentification biométrique
- Stockage sécurisé local
- Conformité RGPD et COPPA
- Données de localisation chiffrées

## 📋 Tâches Restantes

### Priorité Haute
- [ ] Implémenter la carte interactive avec React Native Maps
- [ ] Finaliser le système de géofencing
- [ ] Créer le système d'alertes SOS
- [ ] Configurer Firebase Backend

### Priorité Moyenne
- [ ] Développer le chat familial
- [ ] Ajouter la surveillance de batterie
- [ ] Implémenter les fonctionnalités premium
- [ ] Système de notifications push

### Priorité Basse
- [ ] Support des montres GPS
- [ ] Écoute environnementale
- [ ] Contrôle parental avancé
- [ ] Tableau de bord web

## 🧪 Tests

Le projet utilise Jest et React Native Testing Library pour les tests.

```bash
npm test              # Lancer tous les tests
npm run test:watch    # Tests en mode watch
```

## 📱 Déploiement

### Android
```bash
npx expo build:android
```

### iOS
```bash
npx expo build:ios
```

### Avec EAS Build (recommandé)
```bash
npm install -g eas-cli
eas build --platform android
eas build --platform ios
```

## 🤝 Contribution

1. Fork le projet
2. Créer une branche feature (`git checkout -b feature/AmazingFeature`)
3. Commit les changements (`git commit -m 'Add some AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 📞 Support

Pour toute question ou support, contactez l'équipe de développement.

---

**Développé avec ❤️ pour la sécurité des familles**