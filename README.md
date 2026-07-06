# HealthDigest APKs

Dernière version : **v3e-dual-transport**.

Cette version corrige le problème “la montre dit envoyé mais le téléphone ne récupère rien” en utilisant deux canaux Wear OS Data Layer :

1. `MessageClient.sendMessage` pour l’envoi immédiat ;
2. `DataClient.putDataItem` urgent pour un transport persistant plus fiable.

Le téléphone écoute maintenant les deux :

- `onMessageReceived` ;
- `onDataChanged`.

L’écran téléphone affiche aussi :

- total de mesures stockées ;
- dernière donnée reçue ;
- dernière source (`message` ou `dataitem`) ;
- dernier appareil.

## Assets

- `HealthDigest-phone-inapp-dual.apk` — application téléphone Android/Redmi.
- `HealthDigest-watch-dual.apk` — application OnePlus Watch 3 / Wear OS.

## Installation propre recommandée

Téléphone :

```bash
adb uninstall com.healthdigest.app || true
adb install HealthDigest-phone-inapp-dual.apk
```

Montre :

```bash
adb -s DEVICE_ID_WATCH uninstall com.healthdigest.watch || true
adb -s DEVICE_ID_WATCH uninstall com.healthdigest.app || true
adb -s DEVICE_ID_WATCH install HealthDigest-watch-dual.apk
```

## Test

1. Ouvrir l’app téléphone.
2. Autoriser les notifications.
3. Ouvrir HealthDigest Watch.
4. Appuyer sur `Test tunnel`.
5. Sur téléphone, appuyer sur `Actualiser le digest`.
6. Vérifier `Dernière source : message` ou `dataitem`.

