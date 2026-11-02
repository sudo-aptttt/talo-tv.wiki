# 🚀 Fonctionnalités & Architecture Technique

**Talo TV** repose sur une architecture hybride moderne conçue pour concilier les performances matérielles d'un conteneur natif Android TV en **Kotlin** et la souplesse d'une interface graphique ultra-fluide à **60 FPS**.

```mermaid
flowchart TD
    subgraph Remote["Télécommande TV (D-Pad)"]
        KHome["Bouton Accueil"]
        KSet["Bouton Paramètres"]
        KFav["Bouton Favoris"]
        KLive["Bouton Live TV"]
    end

    subgraph Native["Couche Native Android (Kotlin / SDK 34)"]
        AS["TaloAccessibilityService\n(Intercepteur Matériel)"]
        VPN["TaloVpnService\n(Bouclier Shield Zéro-Allocation)"]
        Main["MainActivity\n(Sandbox WebView Durcie & Pont TVOS)"]
    end

    subgraph UI["Moteur Graphique TV (Web 60 FPS)"]
        Grid["Grille Apps & Dock"]
        Side["Volet Latéral Paramètres"]
        ShieldUI["Gestionnaire Shield & Débloat"]
        Wx["Scènes Météo & Horloge"]
    end

    subgraph System["Système Android TV & Streaming"]
        Cast["Google Cast / MediaShell\n(Exclusion VPN / 100% Fonctionnel)"]
        DRM["Apps Officielles 4K Widevine L1\n(Netflix, Prime, Disney+, etc.)"]
        HA["Home Assistant & Doorbell"]
    end

    Remote --> AS
    AS --> Main
    Main <--> UI
    UI --> ShieldUI
    ShieldUI --> VPN
    VPN -.->|Bypass Local| Cast
    Main --> DRM
    UI --> HA
```

---

## 🎨 Conception Graphique & Ergonomie TV

### Rendu Fluide 60 FPS & Moteur Leanback
* Moteur de rendu optimisé avec accélération matérielle GPU.
* Navigation 100% au D-Pad : transitions sans latence, focus synchronisé et aucun pointeur de souris factice.
* Fonds d'écran météo dynamiques (**Alpine Mountain**) évoluant en temps réel selon les conditions météo locales (ensoleillé, pluie, brouillard, orage, nuit, etc.).
* Horloge design grand format utilisant la typographie haute lisibilité Antonio.

### Dock Personnalisable & Grille d'Applications
* Dock inférieur flottant configurable (accès rapide à vos 4 à 6 applications préférées).
* Grille complète des applications installées sur le téléviseur avec bannières Android TV officielles et icônes adaptatives de secours.

---

## 🛡️ Talo Shield : Sécurité, Anti-Pub & Débloat TV

Le système **Talo Shield** combine trois niveaux de protection directement intégrés :

### 1. Bouclier VPN Local (Zéro-Allocation & Haute Performance)
* Implémenté dans `TaloVpnService.kt`, il agit comme un proxy DNS local ultraléger interceptant les requêtes vers les serveurs de publicités, de trackers et de télémétrie.
* **Architecture zéro-allocation** : réutilisation des tampons réseau (`inBuf`, `outBuf`, `replyBuf`) et transfert UDP zero-copy pour garantir une latence DNS nulle et préserver le processeur de la TV.
* Basculement automatique en cas de coupure (AdGuard DNS Primaire `94.140.14.14` et Secondaire `94.140.15.15`).

### 2. Préservation Intégrale de Google Cast (Garantie 100%)
* Les paquets système dédiés à la diffusion Google Cast (`com.google.android.apps.mediashell`, `com.google.android.gms`, etc.) sont formellement exclus du tunnel VPN via `addDisallowedApplication`.
* La directive `allowBypass()` autorise le routage direct du réseau local (mDNS, SSDP, DLNA).
* **Résultat** : la diffusion depuis smartphone ou tablette (YouTube, Netflix, Spotify, recopie d'écran) fonctionne sans interruption.

### 3. Débloatage Direct sur la TV (Zéro PC Requis)
* Détecte les composants superflus de Google TV (recommandations sponsorisées Leanback, services publicitaires d'arrière-plan, collecteurs de bugs).
* **Mode groupé (« Optimiser »)** : neutralise en tâche de fond l'activité réseau des bloatwares sans spam d'intent ni écran noir.
* **Gestion individuelle** : permet de désactiver les applications système au cas par cas directement avec la télécommande.

---

## ⚡ Interception Télécommande (`TaloAccessibilityService`)

Le service d'accessibilité de Talo TV transforme l'expérience utilisateur en interceptant les touches matérielles clés :

* **Touche Paramètres (Settings)** : au lieu d'ouvrir le menu lourd et envahissant d'Android TV, la touche ouvre instantanément le volet latéral épuré de Talo TV.
* **Touche Accueil (Home)** : intercepte les retours intempestifs vers le lanceur Google TV en moins de 30 ms.
* **Touche Favoris (Watchlist / Bookmark)** : lance votre application favorite définie ou ouvre la liste de sélection.
* **Touche Live TV (Direct / Guide)** : bascule directement sur votre application de télévision en direct préférée.

---

## 🔒 Sécurité du Conteneur & Préservation des Certifications

* **Sandbox WebView Stricte** : désactivation complète de `allowFileAccess`, `allowContentAccess` et des URL locales. Protection contre les attaques *Path Traversal* dans le serveur de ressources locales via vérification du chemin canonique.
* **DRM Widevine L1 Préservés** : Talo TV ne roote pas l'appareil et ne modifie pas les partitions protégées. Les flux 4K HDR, Dolby Vision et Dolby Atmos des applications officielles (Netflix, Prime Video, Disney+, Canal+, OQEE) restent intacts.
* **Android 14 (API 34) Ready** : conformité complète avec les nouvelles exigences de services d'arrière-plan (`foregroundServiceType="systemExempted"`).
* **Maison Connectée (Smart Home)** : pont natif pour l'intégration de Home Assistant et la notification vidéo de sonnette connectée (Doorbell).
