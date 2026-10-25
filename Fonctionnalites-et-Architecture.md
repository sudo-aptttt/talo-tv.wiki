# 🚀 Fonctionnalités & Architecture Technique

**Talo OS** a été entièrement pensé pour offrir une expérience télévisuelle réactive, fluide et élégante tout en conservant l'intégrité logicielle complète du **Google TV Streamer 4K**.

---

## 🎨 Conception Visuelle & Moteur Graphique

### Rendu Ultra 60 FPS
* Développé avec **Jetpack Compose for TV** et le compilateur Kotlin 2.0.
* Exploite le processeur graphique du Google TV Streamer 4K pour afficher des effets de flou translucide (frosted glass) en temps réel sans saccade d'affichage.
* Prise en charge native de la résolution **4K UHD (3840x2160)** avec gestion des espaces colorimétriques étendus HDR10+ et Dolby Vision.

### TopShelf Dynamique
* Présentation grand format en partie supérieure de l'écran.
* Met en avant vos contenus récents et vos favoris sans interruption publicitaire.

### Dock Flottant & Tiroir d'Applications
* Accès instantané à vos applications de streaming préférées (Netflix, Disney+, Prime Video, OQEE by Free, YouTube, etc.).
* Organisation personnalisable de la grille d'applications.

---

## ⚡ Architecture Système & Démarrage

### Interception au Démarrage (`BOOT_COMPLETED`)
Talo OS s'enregistre auprès du système Android TV via le `BootReceiver`. Dès l'alimentation électrique ou le réveil du Google TV Streamer 4K, Talo OS s'initialise en tâche de fond pour être prêt instantanément.

### Réactivité de la Télécommande (<30ms)
Le service d'arrière-plan `HomeKeyAccessibilityService` écoute l'événement matériel de la touche **Home** de la télécommande vocale Google. Dès que la touche est pressée, Talo OS reprend la main sans afficher l'interface d'origine et sans solliciter de serveurs distants.

---

## 🛡️ Préservation des Certifications & DRM Widevine L1

Une question fréquente concerne la qualité de diffusion des applications de streaming :

* **Aucune modification système invasive** : Talo OS ne roote pas votre appareil et ne modifie pas les partitions système (`/system`, `/vendor`).
* **Intents Android TV Officiels** : Lorsque vous cliquez sur un film dans Netflix, Disney+ ou Prime Video, Talo OS envoie un `Intent` natif direct vers l'application officielle du Play Store.
* **Résultat** : Toutes les clés de chiffrement matériel **Widevine L1** restent 100% valides. Vous bénéficiez des flux **4K HDR, Dolby Vision et Dolby Atmos** sans aucune dégradation.
* **Mises à Jour Google TV Intactes** : Les correctifs de sécurité mensuels et les montées de version d'Android TV continuent d'être proposés et installés normalement par Google.

---

## 🔒 Sécurité & Mode Perdu (`RemoteLockOverlayService`)

Talo OS intègre un système de verrouillage d'écran sécurisé pour les environnements partagés, locatifs ou professionnels :

* **Écran de verrouillage infranchissable** : L'overlay se superpose à toutes les couches système en priorité maximale.
* **Protection par code PIN** : Déverrouillage uniquement après saisie du code PIN défini par l'administrateur.
* **Message personnalisable** : Affiche les coordonnées ou instructions en cas de verrouillage à distance.
* **Chiffrement local** : Les codes d'accès et jetons de synchronisation sont chiffrés localement dans le trousseau de clés matériel Android (Keystore).

---

## ☁️ Écosystème Web Privé Optionnel (`/WEB`)

Pour les utilisateurs disposant d'une infrastructure personnelle :
* Une passerelle serveur privée (déployable sur Raspberry Pi 5 / YunoHost) permet de centraliser la configuration de plusieurs téléviseurs.
* Base de données PostgreSQL avec Drizzle ORM.
* Synchronisation chiffrée de bout en bout de l'agencement du dock et des favoris.
