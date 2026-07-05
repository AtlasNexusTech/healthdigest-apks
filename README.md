# HealthDigest APKs

Téléchargements APK pour **HealthDigest v3b**.

Cette release contient deux APKs séparés, non minifiés :

- `HealthDigest-phone.apk` — application téléphone Redmi / Android.
- `HealthDigest-watch.apk` — application OnePlus Watch 3 / Wear OS.

## Fonctionnalités v3b

### Module téléphone

- reçoit les messages de la montre via Wear OS Data Layer ;
- stocke les mesures dans Room ;
- affiche une notification immédiate quand des données montre arrivent ;
- programme un digest périodique toutes les 3h, silencieux entre 23h et 08h.

### Module montre

- écran Wear OS minimal ;
- bouton `Démarrer collecte FC/pas` ;
- collecte réelle fréquence cardiaque + pas via Wear OS Health Services quand la montre expose ces données ;
- envoie les données au téléphone via Data Layer ;
- bouton `Test tunnel` conservé pour diagnostiquer la connexion montre → téléphone.

## Installation

### Téléphone Redmi

```bash
adb install -r HealthDigest-phone.apk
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
adb uninstall com.healthdigest.app
adb -s DEVICE_ID_WATCH uninstall com.healthdigest.watch
```

puis réinstaller les deux APKs.

## Notes

- Les APKs sont des builds de test sideload.
- La collecte avancée SpO₂ / HRV / sommeil n'est pas encore complète dans cette v3b.
- La version actuelle priorise le chemin utile minimal : montre → téléphone → stockage → notification.
