# Changelog

Toutes les modifications notables de ce projet seront documentées dans ce fichier.

Le format est basé sur [Keep a Changelog](https://keepachangelog.com/fr/1.0.0/),
et ce projet adhère au [Semantic Versioning](https://semver.org/lang/fr/).

## [Non publié]

### Maintenance
- Pigeon passé de 29 à 31, code natif et Dart régénéré
- Android : AGP 9.5.3 et Kotlin 2.5.0 ; Gradle 9.9.4 dans l'exemple
- Exemple : intégration CocoaPods retirée (SPM uniquement), dépendance `cupertino_icons` inutilisée supprimée
- CI : `actions/checkout` v7 et `actions/setup-java` v6
- Exemple : migration vers `material_ui`, Flutter 3.47 minimum (le plugin reste compatible 3.44)
- Exemple : suppression du test `widget_test.dart`, obsolète et en échec

### Corrections
- Android : les tests unitaires Kotlin ne compilaient pas avec `android.builtInKotlin=true`

## [1.2.0] - 2026-10-20

### ⚠️ Prérequis
- **Flutter** : Version minimale passée à Flutter 3.44 / Dart 3.12

### ⚠️ Changement de comportement : stockage des fichiers
- Tous les fichiers produits (scans et compressions) sont écrits dans un sous-dossier dédié du **cache**
  de l'application :
  - **iOS** : `Library/Caches/capture_helper/` (auparavant `tmp/`, et à côté de la source pour les compressions)
  - **Android** : `cacheDir/capture_helper/` (auparavant `filesDir`, persistant)
- Ces fichiers sont temporaires : l'application doit **copier** ceux qu'elle souhaite conserver
- Nouvelle méthode `clearTemporaryFiles()` pour vider ce dossier

### Ajouts
- **Nettoyage** : Nouvelle méthode `CaptureHelper().clearTemporaryFiles()` qui supprime tous les fichiers
  produits par le plugin (sous-dossier `capture_helper/` du cache). Retourne `true` en cas de succès.

- **Capture automatique/manuelle** : Nouveau paramètre `useAutomaticCapture` dans `CaptureHelperScanOptions`
  - `true` (défaut) : La photo est prise automatiquement dès que le document est détecté
  - `false` : L'utilisateur doit appuyer manuellement sur le bouton pour capturer
  - ✅ **Android** : Pleinement fonctionnel (utilise `SCANNER_MODE_BASE` pour le mode manuel)
  - ⚠️ **iOS** : Option ignorée car VisionKit ne supporte pas la désactivation de la capture automatique

- **Limite de pages** : Nouveau paramètre `pageLimit` dans `CaptureHelperScanOptions`
  - `0` (défaut) : Aucune limite, l'utilisateur peut scanner autant de pages qu'il souhaite
  - `N > 0` : Limite le scanner à N pages maximum
  - ✅ **Android** : Le scanner se ferme automatiquement après N pages
  - ⚠️ **iOS** : Le scanner ne se ferme pas automatiquement, mais seules les N premières pages sont retournées
  - Nouveau champ `ignoredPageCount` (et `hasIgnoredPages`) dans `CaptureHelperScanResult` : nombre de pages
    capturées puis ignorées car au-delà de la limite (toujours 0 sur Android)

### Corrections
- **Android** : Les options de scan (`outputFormat`, `useAutomaticCapture`, `pageLimit`) étaient ignorées
  car le message Pigeon n'était pas décodé correctement par un codec écrit à la main. Le plugin utilise
  désormais l'API Pigeon générée (`DocumentScannerApi`) ; le format PNG est bien pris en compte sur Android.
- **Android** : Suppression de la limite implicite de pages, `pageLimit = 0` signifie réellement « illimité »
- **Android** : `autoCompress` est désormais appliqué après le scan (il était ignoré, seul iOS compressait)
- **Android** : Les fichiers compressés sont nommés `<nom>_compressed.<ext>` comme sur iOS ; l'ancien nommage
  par timestamp pouvait faire écraser des pages compressées dans la même milliseconde
- **Android** : `compressPdf` renvoie une erreur explicite (non supporté) au lieu d'un `channel-error`
- **Android** : Un second scan lancé pendant un scan en cours est refusé (`ALREADY_ACTIVE`)
- **iOS** : Recherche du view controller via la scène active (compatible UIScene) et présentation
  au-dessus d'un éventuel écran modal ; remplace `UIApplication.shared.windows`, déprécié

### Maintenance
- **iOS** : Support de **Swift Package Manager** (en plus de CocoaPods)
  - Sources déplacées de `ios/Classes` vers `ios/capture_helper/Sources/capture_helper`
  - Privacy manifest (`PrivacyInfo.xcprivacy`) désormais embarqué, avec déclaration de l'accès
    aux métadonnées de fichiers (`NSPrivacyAccessedAPICategoryFileTimestamp`, raison `C617.1`)
  - Podspec : métadonnées complétées (version, description, auteur, licence)
- **Android** : Migration vers le Kotlin intégré d'AGP 9 (suppression de `kotlin-android`)
  - Compatible avec les apps en `android.builtInKotlin=true` comme `false`
- **Android** : ML Kit Document Scanner `16.0.0-beta1` → `16.0.0` (stable)
- **Pigeon** : 22.7 → 29.0 (méthodes `@asyncCallback` pour conserver les signatures à callback)
  - Ajout de la dépendance `meta`, requise par le code généré
- **Lints** : `flutter_lints` 5 → 6, suppression du plugin d'analyse `custom_lint` inutilisé

### Exemple
- Ajout de contrôles UI pour tester les nouvelles options (capture automatique, limite de pages 0-10)
- AGP 9.1.0, Kotlin 2.4.0 et Gradle 9.3.1
- Migrations Flutter 3.47 (cycle de vie UIScene, iOS 15 minimum, `NSCameraUsageDescription`)

## [1.1.1]
- **Flutter** : Mise à jour du sample

## [1.1.0]

### Ajouts
- **Support PNG** : Nouveau paramètre `outputFormat` dans `CaptureHelperScanOptions`
  - Permet de choisir entre JPEG (par défaut) et PNG
  - JPEG : Plus léger, compression avec perte
  - PNG : Plus lourd, compression sans perte, idéal pour schémas/diagrammes
- Nouvel enum `OutputFormat` avec valeurs `jpeg` et `png`

### Améliorations
- Compression d'images supporte maintenant PNG et JPEG automatiquement
- Détection automatique du format d'image lors de la compression

## [1.0.2]
- **iOS** : Fix crash au premier scan sur appareil réel
  - Ajout de `DispatchQueue.main.async` dans le callback de permission caméra
- **Android** : Ajout explicite de la permission CAMERA dans AndroidManifest.xml
  - Améliore la clarté et la compatibilité

## [1.0.1]

- **Flutter** : Downgrade sdk: ^3.9.0 -> ^3.8.0

## [1.0.0]
### iOS | Android | Flutter

- Version initiale du plugin avec support complet iOS et Android.

### Fonctionnalités

#### Scanner de documents
- Numérisation de documents avec détection automatique des bords
- Support multi-pages en une seule session
- Interface native sur iOS (VisionKit) et Android (ML Kit)
- Gestion automatique des permissions caméra
- Sauvegarde sécurisée dans le répertoire privé de l'application

#### Compression d'images
- Compression d'images avec contrôle de qualité (0-100%)
- Format JPEG optimisé
- Statistiques de compression (taille originale/compressée, ratio)

#### API publique
- `isScanningAvailable()` - Vérification de disponibilité du scanner
- `scanDocument()` - Numérisation de documents avec options
- `compressImage()` - Compression d'images JPEG
- `compressPdf()` - Compression de fichiers PDF (iOS uniquement)

#### Documentation
- README complet avec guide de démarrage rapide
- EXAMPLES.md avec 6 exemples détaillés
- CHEATSHEET.md pour référence rapide
- SPECS.md - Spécifications fonctionnelles
- TECHS.md - Guide de développement technique
- TROUBLESHOOTING.md - Guide de dépannage

#### Application exemple
- Interface complète avec démonstration des fonctionnalités
- Page d'accueil avec scan de documents
- Page de détails avec visualisation et compression
- Slider de qualité interactif
- Affichage des statistiques en temps réel

#### Architecture technique
- Communication type-safe avec Pigeon
- Codec personnalisé pour gestion des données
- BasicMessageChannel pour iOS et Android
- Tests unitaires et d'intégration
- Scripts de génération automatique

### Exigences

- Flutter SDK : >=3.3.0
- Dart SDK : >=3.8.0
- iOS : 13.0+ (appareil physique requis, pas de simulateur)
- Android : API 21+ avec Google Play Services
- Java : 17, 21 ou 23

### Dépendances

- `plugin_platform_interface: ^2.0.2`
- `flutter_lints: ^5.0.0`
- `pigeon: ^22.7.4` (dev)
- iOS : VisionKit framework
- Android : ML Kit Document Scanner v16.0.0-beta1

### Limitations

- iOS ne fonctionne que sur appareil physique
- Android nécessite Google Play Services
- Un seul scan actif à la fois

### Roadmap

- **Version 1.1** : ✅ Support PNG (complété)
- **Version 1.2** : Configuration qualité avancée (maxPageCount, allowGalleryImport, résolution), OCR optionnel, génération PDF
- **Version 2.0** : Support Web, reconnaissance de documents
