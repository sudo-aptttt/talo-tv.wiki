# 📲 Guide d'Installation Rapide (Google TV & Android TV)

Ce guide détaille pas à pas l'installation et la configuration de **Talo TV** sur votre **Google TV Streamer 4K** ou sur n'importe quel téléviseur et boîtier sous **Android TV** (Chromecast, Shield TV, Xiaomi, Sony, TCL, Philips, etc.).

---

## 🌟 Méthode 1 : Code Downloader (Recommandée & Sans Ordinateur)

Cette méthode ne nécessite aucun ordinateur : vous réalisez l'intégralité de l'opération directement depuis votre téléviseur à l'aide de votre télécommande.

### Étape 1 : Prérequis (Une seule fois)
1. Sur votre téléviseur, ouvrez le **Google Play Store**.
2. Recherchez et installez l'application gratuite **Downloader by AFTVnews**.
3. Autorisez l'installation d'applications inconnues :
   * Rendez-vous dans **Paramètres** (icône roue crantée) > **Système** > **À propos**.
   * Descendez jusqu'à la ligne **Build de l'OS Android TV** et appuyez **7 fois de suite** avec le bouton central de la télécommande jusqu'à l'affichage de la notification *"Vous êtes désormais développeur"*.
   * Revenez en arrière dans **Paramètres** > **Applications** > **Sécurité et restrictions** > **Installer des applications inconnues** (ou *Sources inconnues*).
   * Activez l'interrupteur pour **Downloader**.

---

### Étape 2 : Téléchargement et Installation
1. Lancez **Downloader**.
2. Dans le champ URL / Code, entrez simplement le code permanent officiel :
   ```text
   6790525
   ```
3. Cliquez sur **Go**.  
   *Le service AFTVnews vous redirige automatiquement vers la dernière version officielle de Talo TV hébergée sur GitHub.*
4. Une fois le téléchargement terminé (environ 9,6 Mo), sélectionnez **Installer**.
5. Cliquez sur **Ouvrir** pour lancer Talo TV.

---

## 📦 Méthode 2 : Téléchargement Direct de l'APK (Clé USB ou Navigateur)

Si vous préférez installer l'application hors-ligne :

1. Téléchargez la dernière version compilée :  
   👉 [Télécharger talo-tv.apk sur GitHub Releases](https://github.com/sudo-aptttt/talo-tv/releases/latest/download/talo-tv.apk)
2. Copiez le fichier `.apk` sur une clé USB (formatée en FAT32 ou exFAT).
3. Branchez la clé sur le port USB de votre téléviseur ou boîtier TV.
4. À l'aide d'un explorateur de fichiers TV (ex: *File Commander*, *AnExplorer*), ouvrez l'APK et validez l'installation.

---

## 💻 Méthode 3 : Installation Développeur via ADB (Réseau ou USB)

Pour les développeurs et utilisateurs avancés :

1. Activez le **Débogage réseau (ADB)** dans les *Options pour les développeurs* de votre téléviseur.
2. Notez l'adresse IP de votre appareil dans *Paramètres > Réseau et Internet*.
3. Connectez-vous et installez l'application depuis votre terminal :
   ```bash
   adb connect 192.168.x.xxx:5555
   adb install -r android/app/build/outputs/apk/release/app-release.apk
   ```

---

## ⚙️ Configuration Post-Installation (Essentielle)

Pour que Talo TV remplace l'interface d'origine et réagisse parfaitement aux touches de votre télécommande, suivez ces 2 étapes simples :

### 1. Activer le Service d'Accessibilité Talo TV
* Dans Talo TV, rendez-vous dans le volet **Paramètres** > **Autorisations** > **Accessibilité** (ou directement dans les paramètres Android : *Système > Accessibilité*).
* Cliquez sur **Talo TV** et activez le service.
* **À quoi sert ce service ?**
  * Interception instantanée (<30 ms) de la touche **Accueil** pour afficher Talo TV au lieu du lanceur d'origine.
  * Interception de la touche **Paramètres / Roue crantée** de votre télécommande pour ouvrir le volet latéral Talo TV au lieu des réglages système encombrants.
  * Prise en charge des touches rapides **Favoris / Watchlist** et **Live TV / Direct**.

### 2. Définir Talo TV comme Écran d'Accueil par Défaut
* Appuyez sur la touche **Accueil** (icône maison) de votre télécommande.
* Android TV vous propose de choisir votre lanceur :
  * Sélectionnez **Talo TV**.
  * Choisissez **Toujours**.

### 3. Activer Talo Shield (Anti-Pub & Débloatage)
* Dans le volet **Paramètres** > section **Shield** :
  * Cliquez sur **Optimiser** : les bloatwares et serveurs publicitaires en arrière-plan sont neutralisés instantanément sans PC.
  * Activez le **Bouclier VPN local** : vos requêtes DNS sont filtrées en temps réel tout en maintenant la compatibilité Google Cast à 100%.

Votre téléviseur est désormais parfaitement optimisé, ultra-réactif et 100% sans publicité !
