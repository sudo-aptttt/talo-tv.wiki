# 📲 Guide d'Installation Rapide (Google TV Streamer 4K)

Ce guide détaille les différentes méthodes pour installer et configurer **Talo OS** sur votre **Google TV Streamer 4K**.

---

## 🌟 Méthode 1 : Code Downloader (Recommandée)

Cette méthode ne nécessite aucun ordinateur : vous réalisez tout directement depuis votre téléviseur avec la télécommande vocale du Google TV Streamer 4K.

### Prérequis (Une seule fois) :
1. Sur votre Google TV, ouvrez le **Google Play Store**.
2. Recherchez et installez l'application gratuite **Downloader** (par AFTVnews).
3. Activez l'installation d'applications tierces :
   * Allez dans **Paramètres** (roue crantée) > **Système** > **À propos**.
   * Descendez sur **Build de l'OS Android TV** et appuyez **7 fois** sur le bouton central de la télécommande jusqu'à ce que le message *"Vous êtes désormais développeur"* apparaisse.
   * Revenez en arrière dans **Paramètres** > **Applications** > **Sécurité et restrictions** > **Sources inconnues** (ou *Installer des applications inconnues*).
   * Cochez / Activez **Downloader**.

---

### Procédure d'installation :
1. Lancez l'application **Downloader**.
2. Dans la zone de texte URL, entrez le code numérique officiel :
   ```text
   6790525
   ```
3. Cliquez sur **Go**.  
   *Le service AFTVnews va automatiquement vous rediriger vers la toute dernière version de Talo OS hébergée sur GitHub.*
4. Une fois le téléchargement (environ 1.38 Mo) terminé, sélectionnez **Installer**.
5. Cliquez sur **Terminé** (ou **Ouvrir**).

---

## 📦 Méthode 2 : Téléchargement Direct de l'APK

Si vous préférez télécharger l'APK manuellement depuis un navigateur ou une clé USB :

* **Lien permanent de la dernière version stable** :  
  👉 [Télécharger talo-tv.apk sur GitHub Releases](https://github.com/sudo-aptttt/talo-tv/releases/latest/download/talo-tv.apk)
* Copiez le fichier sur une clé USB au format FAT32/exFAT, branchez-la sur le port USB-C du Google TV Streamer 4K, et installez-le à l'aide d'un gestionnaire de fichiers.

---

## 💻 Méthode 3 : Installation via ADB (Ligne de Commande)

Pour les utilisateurs avancés et développeurs :

1. Activez le **Débogage USB / Réseau** dans les *Options pour les développeurs* de votre Google TV Streamer 4K.
2. Identifiez l'adresse IP de votre boîtier dans *Paramètres > Réseau et Internet*.
3. Depuis votre terminal sur PC ou Mac :
   ```bash
   adb connect 192.168.x.xxx:5555
   adb install -r talo-tv.apk
   ```

---

## ⚙️ Configuration Post-Installation (Essentielle)

Pour que Talo OS prenne le relais de l'interface par défaut et intercepte la touche Accueil de votre télécommande :

### 1. Activer le Service d'Interception Accueil (Home Interceptor)
* Rendez-vous dans **Paramètres** > **Système** > **Accessibilité**.
* Repérez la ligne **Talo OS Home Interceptor** (ou *Talo OS*).
* Basculez l'interrupteur sur **Activé** et confirmez.  
*Grâce à ce service, l'appui sur le bouton Accueil de votre télécommande vous ramène instantanément sur Talo OS en moins de 30 millisecondes.*

### 2. Définir Talo OS comme Lanceur par Défaut
* Appuyez sur le bouton **Accueil** (icône maison) de votre télécommande.
* Le système Android TV vous demande quelle application utiliser :
  * Sélectionnez **Talo OS**.
  * Choisissez **Toujours**.

Félicitations ! Votre Google TV Streamer 4K fonctionne désormais sous Talo OS, sans aucune publicité.
