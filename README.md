# My Museum 🏛️

**My Museum** est une application Flutter à caractère **éducatif**, conçue pour explorer la gestion de collections et de lieux culturels tout en découvrant le développement d’une application mobile. Elle rassemble dans une interface unique les musées, les visites, les bibliothèques, les ouvrages et les pays associés. Les données sont conservées localement dans une base SQLite, ce qui permet de consulter et gérer son inventaire directement depuis l’application.

Le projet est ouvert à l’apprentissage et à l’expérimentation : vous pouvez le cloner, étudier son fonctionnement, puis l’améliorer ou l’adapter à vos besoins.

## Fonctionnalités

- **Musées** : consulter la liste, ouvrir les détails et ajouter un musée.
- **Visites** : parcourir les visites enregistrées et en créer de nouvelles.
- **Bibliothèques** : consulter les bibliothèques et en ajouter.
- **Ouvrages** : parcourir les livres, consulter leur fiche, en créer et modifier un ouvrage.
- **Pays** : consulter les pays et en ajouter.
- **Crédits** : accéder à la page de crédits depuis l’accueil.

Les écrans de création sont accessibles depuis leur section correspondante. Les fiches détaillées et les actions de modification apparaissent selon les fonctionnalités proposées dans chaque section.

## Découvrir les interfaces

Au lancement, l’application affiche l’accueil **My Museum** sous forme de tuiles. Touchez une tuile pour ouvrir la section souhaitée : **Musées**, **Visites**, **Bibliothèque**, **Ouvrages** ou **Pays**. Depuis chaque liste, utilisez l’action de création pour ajouter une entrée. La section Ouvrages permet également d’ouvrir les détails d’un livre et de le modifier.

## Lancer le projet

### Prérequis

- Flutter et Dart compatibles avec le SDK du projet (Dart `>=2.16.0 <3.0.0`)
- Un émulateur ou un appareil configuré, ou une cible de bureau prise en charge

### Installation et démarrage

À la racine du dépôt :

```bash
flutter pub get
flutter run
```

Pour choisir une cible lorsqu’il y en a plusieurs :

```bash
flutter devices
flutter run -d <identifiant>
```

## Données et organisation

L’application utilise SQLite via `sqflite`. La base et les fichiers SQL d’exemple sont dans `assets/` (`sqlitedatabase.db`, ainsi que les scripts pour les musées, visites, bibliothèques, ouvrages et pays). Les illustrations de l’interface se trouvent dans `assets/images/`.

Le point d’entrée Flutter est `lib/main.dart`. Les écrans sont regroupés dans `lib/src/routes/`, les modèles dans `lib/src/models/`, les services dans `lib/src/services/` et l’initialisation de la base dans `lib/src/config/`.

## Stack

- Flutter / Dart
- SQLite (`sqflite`)
- Gestion d’état avec `flutter_bloc` et `provider`

