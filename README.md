# public — livrables Terra Battle

Dépôt public de distribution des livrables (APK, manifestes de mise à jour) des projets
de l'organisation `aetherAutomatix`. Le code source reste dans les dépôts privés (ex. `terra-back`) ;
seuls les fichiers de livraison y sont publiés par la CI.

## Contenu
- **`test2/`** — Terra Battle (nouvelle version, jeu web encapsulé dans un APK) :
  - `terra-battle-test2-debug.apk` — APK signé, prêt à installer
  - `version.json` — manifeste de mise à jour (`versionCode`, `versionName`, `url`)

## Mises à jour
L'application vérifie au lancement le manifeste `version.json` (URL en dur dans le code)
et propose l'installation si le `versionCode` distant est supérieur à celui de l'APK installé.
Les fichiers sont servis via `raw.githubusercontent.com` sur la branche `main`.

Ce dépôt est alimenté automatiquement par la CI de `terra-back` (workflow `build-apk.yml`).
Ne pas committer manuellement des livrables : ils seraient écrasés au prochain build.
