# HealthDigest

HealthDigest est un prototype Android + Wear OS pour récupérer des mesures de santé depuis une montre Wear OS et les afficher sur le téléphone, **sans e-mail ni SMTP**.

Le projet fonctionne avec deux APKs :

- **Téléphone Android / Redmi** : reçoit les données, les stocke localement, affiche un digest in-app et envoie des notifications.
- **Montre Wear OS / OnePlus Watch 3** : collecte les mesures disponibles et les envoie au téléphone.

## Télécharger la dernière version

Version actuelle : **v3f-listener-manifest**

- [Télécharger l’APK téléphone](https://github.com/AtlasNexusTech/healthdigest-apks/releases/latest/download/HealthDigest-phone-v3f.apk)
- [Télécharger l’APK montre](https://github.com/AtlasNexusTech/healthdigest-apks/releases/latest/download/HealthDigest-watch-v3f.apk)

Page release :

https://github.com/AtlasNexusTech/healthdigest-apks/releases/latest

## Correction importante v3f

La v3e ajoutait un canal `DataItem`, mais le manifeste Android du téléphone ne déclarait pas encore l’événement Wear OS `DATA_CHANGED`. Résultat : la montre pouvait dire “envoyé”, mais le téléphone ne réveillait pas forcément le service de réception.

La v3f corrige le manifeste téléphone :

- service `WatchSyncListenerService` avec permission `com.google.android.gms.permission.BIND_LISTENER` ;
- intent `MESSAGE_RECEIVED` pour `/healthdigest/watch-batch` ;
- intent `DATA_CHANGED` pour `/healthdigest/watch-batch-data`.

## Fonctionnalités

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

## Installation propre recommandée

### Téléphone

```bash
adb uninstall com.healthdigest.app || true
adb install HealthDigest-phone-v3f.apk
```

### Montre Wear OS

```bash
adb -s DEVICE_ID_WATCH uninstall com.healthdigest.watch || true
adb -s DEVICE_ID_WATCH uninstall com.healthdigest.app || true
adb -s DEVICE_ID_WATCH install HealthDigest-watch-v3f.apk
```

## Test rapide

1. Installer l’APK téléphone v3f.
2. Autoriser les notifications.
3. Installer l’APK montre v3f.
4. Ouvrir **HealthDigest Watch**.
5. Appuyer sur **Test tunnel**.
6. Sur le téléphone, appuyer sur **Actualiser le digest**.
7. Vérifier :
   - **Total mesures stockées**
   - **Dernière donnée reçue**
   - **Dernière source** (`message` ou `dataitem`)

## Limites actuelles

- FC/pas : branchés via Health Services quand disponibles.
- SpO₂, HRV et sommeil : pas encore fiabilisés en collecte réelle continue.
- Ce repo contient uniquement les APKs publiés, pas encore le code source complet de l’app.
