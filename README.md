# Tunisia CoRide

Application mobile Flutter dédiée au **covoiturage en Tunisie**, basée sur **Firebase** (authentification, Firestore, stockage et notifications).

L’objectif : permettre aux conducteurs de publier des trajets et aux passagers de rechercher, réserver et communiquer facilement.

## Fonctionnalités clés

- Authentification & sécurité : inscription / connexion par email, réinitialisation de mot de passe.
- Profil utilisateur : nom, téléphone, photo (stockés côté Firestore).
- Publication de trajets : origine, destination, date/heure, places disponibles, prix, description et préférences.
- Recherche de trajets : filtrage par ville + date, affichage des trajets “upcoming”.
- Réservation : création de demandes de réservation avec transaction Firestore.
- Messagerie in-app : conversations et lecture des messages en temps réel.
- Notifications : badge et centre de notifications (Firestore + FCM).
- Détails trajet : vue complète, options, et actions conducteur/passager.
- Évaluation (optionnel) : noter le conducteur après le trajet.
- Paiement : écran présent, mais paiement en ligne **à finaliser** (mentionné comme “bientôt disponible”).

## Stack technique

- **Frontend** : Flutter (Dart), UI dans `lib/` (screens et widgets).
- **Backend** : Firebase
  - `firebase_auth` (authentification)
  - `cloud_firestore` (données)
  - `firebase_storage` (stockage, si nécessaire)
  - `firebase_messaging` (notifications push)
- **Autres dépendances** : `provider`, `go_router`, `geolocator`, `geocoding`, etc.

## Prérequis

- Flutter SDK installé
- Un projet Firebase prêt
- (Optionnel) Android Studio / SDK Android si vous lancez sur Android
- (Optionnel) Xcode si vous lancez sur iOS

## Installation & configuration

1. Installer les dépendances Flutter :

```bash
flutter pub get
```

2. Configurer Firebase (recommandé via FlutterFire CLI) :

- Créez un projet sur https://console.firebase.google.com
- Activez :
  - Firebase Authentication (email/password)
  - Cloud Firestore
  - Cloud Storage (si vous utilisez des photos/avatars)
  - Cloud Messaging (pour notifications)
- Ajoutez votre application Android et/ou iOS dans la console Firebase
- Lancez :

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

Cela mettra à jour `lib/firebase_options.dart` (et les fichiers natifs si nécessaire).

## Lancer l’application

Selon la plateforme :

```bash
flutter run -d android
flutter run -d ios
flutter run -d chrome
flutter run -d windows
```

## Structure Firestore (modèle simplifié)

Les écrans s’attendent en particulier à :

- `users/{userId}` : profil utilisateur (name, email, phone, photoUrl, createdAt…)
- `trips/{tripId}` : trajets (driverId, departureLocation, arrivalLocation, date, availableSeats, price, status…)
- `bookings/{bookingId}` : réservations (tripId, passengerId, seatsBooked, status…)
- `conversations/{conversationId}` + `conversations/{conversationId}/messages`
- `notifications` : notifications liées à `userId` et champ `isRead`

## Tests

```bash
flutter test
```

## Dépannage (erreurs fréquentes)

- **Erreur Firestore liée aux index** : certaines requêtes `where` + `orderBy` peuvent nécessiter des index composites. Firebase affiche en général le lien pour créer l’index.
- **Écran vide côté contenu** : vérifiez que les collections existent et que les champs attendus sont bien renseignés.
- **Échec d’auth / connexion** : contrôlez que `firebase_options.dart` et la plateforme cible correspondent bien au projet Firebase.

## Remarque produit / roadmap

- Le paiement en ligne n’est pas encore finalisé : l’écran `payment_screen` est en mode informatif.
