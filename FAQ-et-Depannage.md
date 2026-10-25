# ❓ FAQ & Dépannage

Retrouvez ici les réponses aux questions les plus fréquentes ainsi que les solutions aux éventuels problèmes rencontrés.

---

## 📋 Questions Générales

### Talo OS est-il payant ou contient-il des abonnements ?
Non. Talo OS est un projet open-source sous licence **PolyForm Noncommercial 1.0.0**. Il est totalement gratuit pour un usage personnel et ne contient aucun abonnement, aucune publicité et aucun achat intégré.

### Est-ce que Talo OS annule la garantie de mon Google TV Streamer 4K ?
Absolument pas. Talo OS s'installe comme n'importe quelle application Android TV standard (APK). Il ne modifie pas le micrologiciel (firmware), ne roote pas l'appareil et ne déverrouille pas le bootloader.

### Vais-je continuer à recevoir les mises à jour logicielles de Google ?
Oui. Votre Google TV Streamer 4K continuera de recevoir automatiquement et régulièrement toutes les mises à jour système et correctifs de sécurité fournis par Google.

### Puis-je regarder Netflix, Disney+, Prime Video et Canal+ en 4K Dolby Vision ?
Oui. Talo OS délègue la lecture aux applications officielles certifiées téléchargées sur le Google Play Store. Vos certifications DRM matérielles **Widevine L1** restent intactes.

---

## 🛠️ Dépannage & Résolution des Problèmes

### L'appui sur le bouton Accueil de la télécommande me renvoie sur l'ancien écran Google TV.
**Cause** : Le service d'accessibilité de Talo OS n'a pas été activé ou a été réinitialisé suite à un redémarrage système.  
**Solution** :
1. Allez dans les **Paramètres** de votre TV (roue crantée).
2. Rendez-vous dans **Système** > **Accessibilité**.
3. Assurez-vous que **Talo OS Home Interceptor** est bien sur **Activé**.
4. Appuyez sur le bouton Accueil et choisissez **Talo OS** > **Toujours**.

---

### Le code Downloader `6790525` ne lance pas le téléchargement.
**Causes possibles & solutions** :
1. **Accès réseau** : Vérifiez que votre Google TV Streamer 4K est bien connecté à Internet (Ethernet ou Wi-Fi).
2. **Autorisations Downloader** : Assurez-vous que Downloader a l'autorisation d'accéder au stockage dans *Paramètres > Applications > Downloader > Autorisations*.
3. **Lien alternatif direct** : Si vous rencontrez un souci temporaire avec le service de redirection court, entrez directement l'adresse complète dans Downloader :
   ```text
   https://github.com/sudo-aptttt/talo-tv/releases/latest/download/talo-tv.apk
   ```

---

### Comment mettre à jour Talo OS quand une nouvelle version sort ?
Il vous suffit d'ouvrir à nouveau l'application **Downloader** et de retaper le code :
```text
6790525
```
Ce code renvoie en permanence vers la dernière version stable publiée (`releases/latest`). Le nouveau paquet écrasera l'ancien tout en conservant vos réglages et dispositions d'applications.

---

### Comment désinstaller Talo OS si je souhaite revenir à l'interface d'origine ?
1. Allez dans **Paramètres** > **Applications** > **Afficher toutes les applications**.
2. Sélectionnez **Talo OS**.
3. Cliquez sur **Désinstaller**.  
Votre Google TV Streamer 4K retrouvera instantanément son interface d'origine sans laisser de traces.

---

## 🐛 Signaler un Problème ou Suggérer une Amélioration

Si vous constatez un comportement inattendu ou souhaitez proposer une amélioration :
* Ouvrez un ticket directement sur le [Dépôt GitHub des Issues](https://github.com/sudo-aptttt/talo-tv/issues).
* Pour les signalements confidentiels de sécurité, utilisez l'onglet officiel [GitHub Private Vulnerability Reporting](https://github.com/sudo-aptttt/talo-tv/security/advisories/new).
