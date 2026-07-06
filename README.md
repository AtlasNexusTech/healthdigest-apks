# HealthDigest APKs

Téléchargements APK pour **HealthDigest**.

La dernière version est **v3d-datalayer-routing**.

Elle corrige le routage Wear OS Data Layer : le téléphone et la montre utilisent maintenant le même package applicatif `com.healthdigest.app`, signé avec la même clé locale, afin que les messages envoyés par la montre soient reçus par le listener du téléphone.

## Assets

- `HealthDigest-phone-inapp.apk` — application téléphone Android/Redmi.
- `HealthDigest-watch-datalayer.apk` — application OnePlus Watch 3 / Wear OS.

## Fonctionnalités

### Téléphone

- digest in-app ;
- plus d’écran e-mail/SMTP ;
- stockage local Room ;
- journal local des dernières mesures ;
- notification immédiate quand des données montre arrivent ;
- digest périodique environ toutes les 3h ;
- silence automatique entre 23h et 08h.

### Montre

- bouton `Démarrer collecte FC/pas` ;
- collecte FC/pas via Wear OS Health Services quand disponible ;
- envoi au téléphone via Wear OS Data Layer ;
- bouton `Test tunnel`.

## Installation recommandée

Comme la version précédente de la montre avait un mauvais package (`com.healthdigest.watch`), désinstalle-la d’abord sur la montre :

```bash
adb -s DEVICE_ID_WATCH uninstall com.healthdigest.watch || true
adb -s DEVICE_ID_WATCH uninstall com.healthdigest.app || true
adb -s DEVICE_ID_WATCH install HealthDigest-watch-datalayer.apk
```

Sur téléphone, désinstalle l’ancienne app si l’écran e-mail apparaît encore :

```bash
adb uninstall com.healthdigest.app || true
adb install HealthDigest-phone-inapp.apk
```

