# HealthDigest

HealthDigest est un prototype Android + Wear OS pour récupérer des mesures de santé depuis une montre Wear OS et les afficher sur le téléphone, **sans e-mail ni SMTP**.

Le projet fonctionne avec deux APKs :

- **Téléphone Android / Redmi** : reçoit les données, les stocke localement, affiche un digest in-app et envoie des notifications.
- **Montre Wear OS / OnePlus Watch 3** : collecte les mesures disponibles et les envoie au téléphone.

## Télécharger la dernière version

Version actuelle : **v3e-dual-transport**

- [Télécharger l’APK téléphone](https://github.com/AtlasNexusTech/healthdigest-apks/releases/latest/download/HealthDigest-phone-inapp-dual.apk)
- [Télécharger l’APK montre](https://github.com/AtlasNexusTech/healthdigest-apks/releases/latest/download/HealthDigest-watch-dual.apk)

Page release :

https://github.com/AtlasNexusTech/healthdigest-apks/releases/latest

## Ce que fait cette version

### Téléphone

- Affichage in-app du digest santé.
- Stockage local des mesures reçues.
- Journal des dernières mesures.
- Notifications Android quand des données arrivent.
- Digest périodique environ toutes les 3h.
- Silence automatique entre 23h et 08h.
- Aucun e-mail, aucun SMTP, aucun identifiant externe.

### Montre

- Écran HealthDigest Watch.
- Bouton **Test tunnel** pour vérifier la liaison montre → téléphone.
- Bouton **Démarrer collecte FC/pas**.
- Lecture fréquence cardiaque / pas via Wear OS Health Services quand la montre expose ces données.
- Envoi au téléphone via Wear OS Data Layer.

## Pourquoi “dual transport” ?

La montre envoie les données avec deux mécanismes Wear OS :

1. `MessageClient.sendMessage` pour l’envoi immédiat.
2. `DataClient.putDataItem(...).setUrgent()` pour un envoi persistant plus fiable.

Le téléphone écoute les deux canaux :

- `onMessageReceived`
- `onDataChanged`

Dans l’app téléphone, le champ **Dernière source** indique quel canal a reçu la dernière donnée :

- `message`
- ou `dataitem`

## Installation recommandée

### Téléphone

Désinstalle l’ancienne version si elle est présente, puis installe l’APK téléphone :

```bash
adb uninstall com.healthdigest.app || true
adb install HealthDigest-phone-inapp-dual.apk
```

### Montre Wear OS

La montre doit recevoir l’APK montre, pas l’APK téléphone.

```bash
adb -s DEVICE_ID_WATCH uninstall com.healthdigest.watch || true
adb -s DEVICE_ID_WATCH uninstall com.healthdigest.app || true
adb -s DEVICE_ID_WATCH install HealthDigest-watch-dual.apk
```

## Test rapide

1. Installer l’APK téléphone sur Android.
2. Autoriser les notifications.
3. Installer l’APK montre sur Wear OS.
4. Ouvrir **HealthDigest Watch**.
5. Appuyer sur **Test tunnel**.
6. Sur le téléphone, appuyer sur **Actualiser le digest**.
7. Vérifier :
   - **Total mesures stockées**
   - **Dernière donnée reçue**
   - **Dernière source**

Si `Dernière source` affiche `message` ou `dataitem`, la liaison montre → téléphone fonctionne.

## Limites actuelles

- FC/pas : branchés via Health Services quand disponibles.
- SpO₂, HRV et sommeil : pas encore fiabilisés en collecte réelle continue.
- Ce repo contient uniquement les APKs publiés, pas encore le code source complet de l’app.

## Dernière release uniquement

Pour éviter la confusion, ce dépôt ne conserve publiquement que la dernière release utile.
