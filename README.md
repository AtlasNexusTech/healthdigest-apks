# HealthDigest APKs

Téléchargements APK pour **HealthDigest**.

La dernière version utile est **v3c-inapp-notifications**.

Elle contient deux APKs séparés, non minifiés :

- `HealthDigest-phone-inapp.apk` — application téléphone Redmi / Android.
- `HealthDigest-watch.apk` — application OnePlus Watch 3 / Wear OS.

## Fonctionnalités v3c

### Module téléphone

- plus aucun écran de configuration e-mail ;
- aucun identifiant SMTP ;
- digest directement dans l’application ;
- réception des mesures de la montre via Wear OS Data Layer ;
- stockage local Room ;
- journal local des dernières mesures ;
- notification immédiate quand des données montre arrivent ;
- digest périodique environ toutes les 3h ;
- silence automatique entre 23h et 08h.

### Module montre

- écran Wear OS minimal ;
- bouton `Démarrer collecte FC/pas` ;
- collecte fréquence cardiaque + pas via Wear OS Health Services quand la montre expose ces données ;
- envoie les données au téléphone via Data Layer ;
- bouton `Test tunnel` pour diagnostiquer la connexion montre → téléphone.

## Installation

### Téléphone Redmi

```bash
adb install -r HealthDigest-phone-inapp.apk
```

Si une ancienne version e-mail reste visible, désinstalle d’abord :

```bash
adb uninstall com.healthdigest.app
adb install HealthDigest-phone-inapp.apk
```

### OnePlus Watch 3

Lister les appareils :

```bash
adb devices
```

Installer sur la montre :

```bash
adb -s DEVICE_ID_WATCH install -r HealthDigest-watch.apk
```

Si Android refuse à cause d'une ancienne signature :

```bash
adb -s DEVICE_ID_WATCH uninstall com.healthdigest.watch
adb -s DEVICE_ID_WATCH install HealthDigest-watch.apk
```

## Notes

- Les APKs sont des builds de test sideload.
- La collecte avancée SpO₂ / HRV / sommeil n'est pas encore complète dans cette version.
- La version actuelle priorise le chemin utile minimal : montre → téléphone → stockage local → digest in-app + notification.
