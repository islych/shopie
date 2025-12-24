# 📱 Shopie Mobile - Application E-commerce React Native

Application mobile e-commerce développée avec React Native et Expo, connectée au backend Spring Boot Shopie.

## 🚀 Fonctionnalités

### ✅ Authentification
- Inscription et connexion utilisateur
- Authentification JWT sécurisée
- Gestion des sessions
- Connexion admin rapide (pour tests)

### ✅ Catalogue Produits
- Affichage des produits avec images
- Recherche de produits en temps réel
- Détails des produits
- Gestion du stock

### ✅ Panier d'Achat
- Ajout/suppression d'articles
- Modification des quantités
- Calcul automatique du total
- Persistance du panier

### ✅ Commandes
- Création de commandes
- Suivi des commandes
- Historique des achats
- Statuts de livraison

### ✅ Paiements
- Simulation de paiement
- Méthodes multiples (Stripe, PayPal, Apple Pay)
- Confirmation de commande

### ✅ Interface Utilisateur
- Design moderne et intuitif
- Navigation par onglets
- Animations fluides
- Compatible Android et iOS

## 🛠️ Technologies Utilisées

- **React Native** 0.73.0
- **Expo** ~50.0.0
- **React Navigation** 6.x
- **AsyncStorage** pour la persistance
- **Expo Vector Icons** pour les icônes
- **Linear Gradient** pour les dégradés

## 📋 Prérequis

1. **Node.js** 18+ installé
2. **Expo CLI** installé globalement
3. **Backend Shopie** en cours d'exécution sur le port 8081
4. **Expo Go** app sur votre téléphone Android

## 🚀 Installation et Démarrage

### 1. Installation des dépendances
```bash
cd shopie-mobile
npm install
```

### 2. Configuration de l'API
Modifiez `src/config/api.js` pour pointer vers votre backend :

```javascript
// Pour émulateur Android
BASE_URL: 'http://10.0.2.2:8081/api'

// Pour appareil physique (remplacez par l'IP de votre ordinateur)
BASE_URL: 'http://192.168.1.XXX:8081/api'
```

### 3. Démarrage de l'application
```bash
npm start
# ou
expo start
```

### 4. Test sur Android
1. Installez **Expo Go** depuis le Play Store
2. Scannez le QR code affiché dans le terminal
3. L'application se lance automatiquement

## 📱 Utilisation

### Comptes de Test
- **Admin** : `admin@shopie.com` / `password`
- **Utilisateur** : Créez un compte via l'inscription

### Navigation
- **Accueil** : Catalogue des produits
- **Panier** : Gestion du panier d'achat
- **Commandes** : Historique des commandes
- **Profil** : Informations utilisateur et paramètres

### Fonctionnalités Principales
1. **Connexion** avec le bouton "Connexion Admin" pour tester rapidement
2. **Parcourir** les produits sur l'écran d'accueil
3. **Rechercher** des produits avec la barre de recherche
4. **Ajouter** des produits au panier
5. **Passer commande** via le processus de checkout
6. **Suivre** vos commandes dans l'onglet Commandes

## 🔧 Configuration Backend

Assurez-vous que votre backend Shopie est configuré avec :

```properties
# Dans backend-ecom/.env
PORT=8081
SPRING_PROFILES_ACTIVE=dev
```

L'application mobile se connecte automatiquement aux endpoints :
- `POST /api/auth/login` - Connexion
- `POST /api/auth/register` - Inscription
- `GET /api/products` - Liste des produits
- `POST /api/cart` - Gestion du panier
- `POST /api/orders` - Création de commandes
- `POST /api/payments` - Traitement des paiements

## 📂 Structure du Projet

```
shopie-mobile/
├── App.js                 # Point d'entrée principal
├── src/
│   ├── config/
│   │   └── api.js         # Configuration API
│   ├── context/
│   │   ├── AuthContext.js # Gestion authentification
│   │   └── CartContext.js # Gestion panier
│   └── screens/
│       ├── LoginScreen.js      # Écran de connexion
│       ├── RegisterScreen.js   # Écran d'inscription
│       ├── HomeScreen.js       # Écran d'accueil
│       ├── ProductDetailScreen.js # Détails produit
│       ├── CartScreen.js       # Écran panier
│       ├── CheckoutScreen.js   # Processus de commande
│       ├── OrdersScreen.js     # Historique commandes
│       └── ProfileScreen.js    # Profil utilisateur
├── package.json
└── app.json
```

## 🐛 Résolution des Problèmes

### Erreur de connexion API
1. Vérifiez que le backend est démarré sur le port 8081
2. Vérifiez l'URL dans `src/config/api.js`
3. Pour appareil physique, utilisez l'IP de votre ordinateur

### Problème d'installation
```bash
# Nettoyer le cache
npm start -- --clear

# Réinstaller les dépendances
rm -rf node_modules
npm install
```

### Erreur Expo
```bash
# Mettre à jour Expo CLI
npm install -g @expo/cli@latest

# Redémarrer le serveur de développement
expo start --clear
```

## 📱 Test sur Appareil Physique

1. **Connectez** votre téléphone au même réseau WiFi que votre ordinateur
2. **Trouvez** l'adresse IP de votre ordinateur :
   ```bash
   # Windows
   ipconfig
   
   # Mac/Linux
   ifconfig
   ```
3. **Modifiez** `src/config/api.js` :
   ```javascript
   BASE_URL: 'http://VOTRE_IP:8081/api'
   ```
4. **Redémarrez** l'application

## 🎯 Fonctionnalités Avancées

- **Gestion d'état** avec Context API
- **Persistance** des données avec AsyncStorage
- **Navigation** fluide avec React Navigation
- **Gestion d'erreurs** complète
- **Interface responsive** pour tous les écrans
- **Animations** et transitions

## 📞 Support

Pour toute question ou problème :
1. Vérifiez que le backend est accessible
2. Consultez les logs dans la console Expo
3. Vérifiez la configuration réseau

---

**🎉 Shopie Mobile est prêt à être testé sur Android ! 📱**

*Développé avec ❤️ pour une expérience e-commerce mobile optimale*