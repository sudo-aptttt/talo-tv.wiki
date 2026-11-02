# ❓ FAQ & Dépannage

Retrouvez ici les réponses aux questions les plus fréquentes et les solutions aux situations courantes sur **Talo TV**.

---

## 📋 Questions Générales

### Talo TV fonctionne-t-il sur tous les téléviseurs ?
Oui. Talo TV est compatible avec :
* Le **Google TV Streamer 4K**.
* Les clés et boîtiers **Chromecast avec Google TV** (HD et 4K).
* Les boîtiers **Nvidia Shield TV**, **Xiaomi Mi Box / TV Stick**, **Nokia Streaming Box**, **Formuler**, etc.
* Tous les téléviseurs sous **Google TV** ou **Android TV** (Sony, Philips, TCL, Hisense, Xiaomi, etc. à partir d'Android 9 jusqu'à Android 14+).

### Est-ce que Talo TV est gratuit et open-source ?
Oui. Talo TV est un projet open-source sous licence **PolyForm Noncommercial 1.0.0**. Il est totalement gratuit pour un usage personnel et ne contient aucune publicité, aucun abonnement et aucun traceur commercial.

### Le Google Cast fonctionne-t-il toujours avec le bouclier Talo Shield ?
**Oui, à 100%.** Contrairement aux VPN classiques qui coupent souvent la diffusion locale, le VPN de Talo Shield intègre une exclusion stricte des modules Google Cast (`com.google.android.apps.mediashell` et services Google Play). Vous pouvez caster des vidéos, de la musique ou votre écran de smartphone vers votre téléviseur sans aucune coupure.

### La qualité 4K HDR, Dolby Vision et Dolby Atmos est-elle préservée ?
**Oui.** Talo TV lance les applications officielles certifiées téléchargées sur le Google Play Store (Netflix, Disney+, Prime Video, OQEE by Free, Canal+, YouTube). Vos clés DRM **Widevine L1** matérielles ne sont pas altérées.

### Vais-je continuer à recevoir les mises à jour logicielles de mon téléviseur ?
**Oui.** Talo TV ne modifie pas les partitions système et ne nécessite aucun root. Toutes les mises à jour de sécurité et mises à jour logicielles de Google continuent d'arriver normalement.

---

## 🛠️ Dépannage & Résolution des Situations

### L'appui sur le bouton Accueil ou Paramètres ouvre l'ancienne interface Google TV.
**Cause** : Le service d'accessibilité de Talo TV n'a pas été activé ou a été réinitialisé après une mise à jour système.  
**Solution** :
1. Dans Talo TV, rendez-vous dans le volet **Paramètres** (icône roue crantée).
2. Ouvrez la section **Autorisations**.
3. Cliquez sur **Service d'accessibilité** (ou dans Android : *Paramètres > Système > Accessibilité*).
4. Activez **Talo TV** et validez la boîte de dialogue.
5. Appuyez sur la touche Accueil et choisissez **Talo TV** > **Toujours**.

---

### Le bouton « Optimiser » ou « Débloat » ne semble pas supprimer l'application d'origine.
**Explication** :  
Sur Android TV, les applications préinstallées par le constructeur ne peuvent pas être désinstallées sans root. Le bouton **Optimiser** de Talo Shield fait ce qu'il y a de plus efficace : il bloque instantanément en tâche de fond tous leurs accès réseau, serveurs de télémétrie et bannières publicitaires. Si vous souhaitez désactiver totalement une application au niveau du système Android, cliquez directement sur l'application dans la liste Shield pour accéder à son écran de désactivation système.

---

### Le code Downloader `6790525` ne lance pas le téléchargement.
**Solutions** :
1. **Connexion Internet** : Vérifiez que votre téléviseur est bien connecté au Wi-Fi ou au câble Ethernet.
2. **Autorisation de stockage** : Dans *Paramètres > Applications > Downloader > Autorisations*, vérifiez que Downloader a l'autorisation d'accéder aux fichiers.
3. **Lien direct de secours** : Dans Downloader, vous pouvez également taper directement l'URL complète :
   ```text
   https://github.com/sudo-aptttt/talo-tv/releases/latest/download/talo-tv.apk
   ```

---

### Comment mettre à jour Talo TV vers une nouvelle version ?
Il vous suffit d'ouvrir à nouveau l'application **Downloader** et de saisir le code permanent :
```text
6790525
```
Ce code pointe en permanence vers la dernière version officielle. Installez simplement la mise à jour par-dessus l'existante : tous vos réglages, profils et favoris sont automatiquement conservés.

---

### Comment désinstaller Talo TV si je souhaite revenir à l'interface d'origine ?
1. Rendez-vous dans **Paramètres** > **Applications** > **Afficher toutes les applications**.
2. Sélectionnez **Talo TV**.
3. Cliquez sur **Désinstaller**.  
Votre téléviseur retrouvera immédiatement son écran d'accueil d'origine sans laisser la moindre trace.

---

## 🐛 Signaler un Problème ou Proposer une Amélioration

* Pour signaler un comportement inattendu : ouvrez une [Issue GitHub](https://github.com/sudo-aptttt/talo-tv/issues).
* Pour un rapport de sécurité confidentiel : utilisez le formulaire [GitHub Private Security Advisories](https://github.com/sudo-aptttt/talo-tv/security/advisories/new).
